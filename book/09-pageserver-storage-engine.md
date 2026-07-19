# 9. The Pageserver Storage Engine

Harbor Bank's `transfer-742` is now represented as versions of Neon keys. The heap page containing `acct-1001` might have a base image at an older LSN and a later WAL delta that records the debit. The credit account, transfer-ledger heap, and index pages have their own histories. The transaction-status key records the commit. The Pageserver must store all of these versions efficiently while supporting new writes, old reads, branches, object storage, and machine failure.

A conventional PostgreSQL heap file is organized primarily by the current physical location of pages. Updating a page eventually overwrites that location. The Pageserver cannot do this: an older branch may still need the previous page, and object stores are a poor place for small random overwrites. Neon instead uses an immutable, log-structured storage engine whose address space has two dimensions: key and LSN.

## A two-dimensional map

A Neon key identifies a relation block or another piece of PostgreSQL state. An LSN identifies a point in WAL history. A stored version therefore occupies a point in `(key, LSN)` space, and a layer file covers a rectangle or line across that space.

```text
             newer LSN
                 ^
                 |     L0 delta: broad key range, recent LSN interval
                 |  +---------------------------------------------+
                 |  +---------------------------------------------+
                 |
                 |  +-----------+ +------------+ +---------------+
                 |  | L1 delta  | | L1 delta   | | L1 delta      |
                 |  +-----------+ +------------+ +---------------+
                 |
                 |  ============= image layer at one LSN =========
                 +-------------------------------------------------> key
                  account pages     transfer pages     metadata
```

[`PersistentLayerDesc`](../pageserver/src/tenant/storage_layer/layer_desc.rs) records a layer's key range and its inclusive-start, exclusive-end LSN range. A delta may span a substantial LSN interval. An image is a snapshot at exactly one LSN, represented as the tiny range `[image_lsn, image_lsn + 1)`. Thinking in rectangles makes compaction, read search, and garbage collection much easier to reason about.

An **LSM tree**, short for log-structured merge tree, accepts writes cheaply into a recent run instead of updating a carefully organized file in place. Recent runs are sealed as immutable files. A read may have to consult several runs, so background **compaction** merge-sorts or repartitions them into fewer, better-organized files. Picture a librarian sealing batches from an incoming tray, then later merging their cards into searchable shelves: ingestion stays fast, while reads and background work pay for the temporary disorder.

Neon's engine is LSM-like because new versions are appended, files become immutable, and background work replaces sets of files with better-organized sets. The analogy stops there. A generic key-value LSM usually asks for the newest value of a key; Neon searches a two-dimensional key-by-LSN history, distinguishes complete page images from replayable WAL, follows branch ancestry, and retains old versions under point-in-time recovery policy. Its L0 and L1 names describe particular layer shapes in this engine, not an arbitrary tower of levels copied unchanged from an off-the-shelf LSM.

Immutability is the enabling constraint. Once a persistent layer has been published, foreground ingest does not edit it. Compaction can construct replacements beside it; readers can keep references to the old layer; and object storage can receive whole objects. A later metadata update changes which immutable objects are live. This is much safer than trying to mutate remote files in place.

## The open and frozen layers

Newly ingested versions first enter an [`InMemoryLayer`](../pageserver/src/tenant/storage_layer/inmemory_layer.rs). The name is historical and slightly misleading. Page images and WAL values are appended to an `EphemeralFile`; memory holds a B-tree mapping compact keys and LSNs to offsets in that file. The append-only file permits the code to release the index lock before reading a value, because existing offsets do not move.

The open layer accepts writes over an LSN interval beginning at `start_lsn`. Its end is unset. When checkpoint-distance or timing policy says to roll it, the Pageserver fixes an exclusive end LSN and makes the layer **frozen**. A frozen layer is no longer writable but has not yet become a persistent historic layer. The timeline can immediately open another layer for later WAL while the flush loop handles the older one.

The distinction is about lifecycle, not temperature:

```text
open ephemeral layer --freeze--> frozen ephemeral layer --flush--> L0 delta layer
       writable                       read-only                     immutable file
```

If the Pageserver crashes, open and frozen ephemeral data is not part of the recovery contract. The timeline's durable metadata points to an earlier `disk_consistent_lsn`, and ingestion repeats WAL from that boundary. This is why safekeepers retain recent WAL until the Pageserver has published stronger durability.

## Delta layers and image layers

A [`DeltaLayer`](../pageserver/src/tenant/storage_layer/delta_layer.rs) contains values for a key range over an LSN range. A value can be a full page image or a WAL record to replay against an older image. Its on-disk file has a summary, a values area, and a disk B-tree mapping `(Key, LSN)` to value offsets. Layer filenames encode the key and LSN ranges, while the summary records the tenant, timeline, ranges, format version, and index location.

Most deltas depend on a previous page. When PostgreSQL creates a relation or extends it with a new page, no previous image exists. Such a value must either contain an image or carry `will_init`, stating that replay can initialize the page from nothing. This small flag is a correctness boundary: reconstruction must reject a chain whose oldest delta requires a missing base.

An [`ImageLayer`](../pageserver/src/tenant/storage_layer/image_layer.rs) contains complete values for a key range at one LSN. Its disk B-tree maps keys directly to image offsets. “Complete” has a useful negative meaning: if a key lies inside the image layer's declared range but is absent from its index, the object did not exist at that snapshot. A reader must not continue into an ancestor and accidentally resurrect an older relation block.

Image layers trade write work and space for shorter reads. Without them, reconstructing a frequently updated account page might require replaying a long chain of debits and credits from initdb. A newer image collapses that chain into a fresh base. Images also prove that sufficiently old delta layers are no longer needed for a covered range, which later enables garbage collection.

## L0 and L1 describe shape, not redundancy

Flushing a normal frozen layer produces an L0 delta. L0 layers generally cover the entire key range and a narrow, recent LSN interval. They do not necessarily contain a value for every key; the broad declared range reflects how ingest grouped recent history rather than a full snapshot. This form is cheap to create sequentially, but a lookup may have to examine several overlapping L0 files.

Compaction reorganizes L0 history into L1 delta layers partitioned by key range. An account-page key then intersects only the relevant L1 partitions instead of every whole-keyspace file. Partitioning matters even more when a layer is not resident: excluding irrelevant files avoids object-store downloads.

L0 and L1 therefore are not two copies maintained in parallel, nor does “level” mean one is durable and the other is not. Both are immutable persistent layers. L0 is optimized for turning recent sequential ingest into files; L1 is optimized for key-local search and manageable object size. During compaction, old L0 files and their L1 replacements can coexist until an atomic catalog update makes the replacement authoritative.

The initial initdb checkpoint is a special case and can create image layers directly. Normal steady-state flush produces L0 deltas, with compaction and image-generation policy deciding later shapes. Chapter 12 follows those transitions and their backpressure.

## Finding a layer without scanning every file

The timeline's [`LayerMap`](../pageserver/src/tenant/layer_map.rs) is the search index over these shapes. It tracks the current open layer, a FIFO of frozen layers, historic persistent-layer coverage, and a separate L0 collection. It is coupled to a layer-file manager that knows whether each logical layer is ephemeral, locally resident, or remote. The code keeps both structures coherent because a descriptor returned by the search index must resolve to a physical layer handle.

Older descriptions sometimes characterize the layer map as a vector. Current read-critical coverage is more sophisticated. For each LSN version, an immutable binary search tree maps key intervals to covering image and delta layers. Those tree versions are themselves indexed by LSN in a `BTreeMap`. Searching `(key, end_lsn)` first selects the appropriate coverage-tree version, then queries it by key. Persistent trees allow a reader holding an old map version to continue safely while background maintenance publishes another.

L0 layers receive a special side index because their full key ranges make the ordinary interval search inefficient. Updates that insert older layers or remove files may require rebuilding later persistent-tree versions, so `LayerMap` batches such changes before flushing the coverage index.

This in-memory structure is an acceleration index, not the authoritative remote catalog. Chapter 13 shows how it is reconstructed from `IndexPart` during attachment. Nor does every descriptor imply a local file. The layer-file manager can turn a remote descriptor into a resident layer by downloading it, while the logical search plan remains the same.

## Reconstructing the debited account page

Suppose the page service asks for account-page key `K_debit` at LSN `L4`, after `transfer-742`. At a high level the timeline performs a backward search:

1. Find the newest layer covering `K_debit` below or at the request boundary.
2. Collect relevant delta records and lower the search boundary.
3. Continue until an image or an initializing record supplies a base.
4. Replay collected records from oldest to newest.

The current vectored implementation in [`timeline.rs`](../pageserver/src/tenant/timeline.rs) generalizes this to many keys. `get_vectored_reconstruct_data_timeline` maintains a fringe of `(layer, LSN range, keyspace)` work, visits the newest relevant layer first, and plans I/O for all intersecting keys together. Each visit either completes some keys, discovers image coverage proving absence, or pushes the unresolved search lower in LSN.

Readers hold a GC cutoff guard while planning and reading. Otherwise maintenance could observe a newly created image, delete an old layer, and invalidate a read that had already planned its path using the previous map. Layer handles also remain readable if compaction changes the current map after I/O has been planned.

If this timeline is a branch and its own layers do not contain a sufficiently old base, reconstruction descends into the ancestor. The requested history is clamped to the child's branch LSN: a child may inherit the parent's page as it existed at branching, never a later parent update. Some auxiliary key ranges are explicitly non-inherited. Chapter 11 develops this copy-on-write behavior.

The final [`reconstruct_value`](../pageserver/src/tenant/timeline.rs) step returns an image directly when no deltas remain. With deltas, the oldest record must initialize the page if there is no image. Most PostgreSQL-specific redo is delegated through [`walredo.rs`](../pageserver/src/walredo.rs) to a per-tenant PostgreSQL redo subprocess. Selected Neon and SLRU records have Rust implementations. The subprocess is sandboxed with no ordinary filesystem or network access, so corrupt tenant WAL cannot simply grant access to other tenants' data.

Chapter 10 traces this read path end to end, including compute hints, waiting for ingestion, vectored I/O, remote hydration, and redo. The storage-engine lesson is the foundation beneath it: a page is not fetched from one permanent slot. It is derived from the newest valid path through immutable history.

## What the engine optimizes

The Pageserver has moved cost away from foreground random overwrites. Ingest mostly appends to an ephemeral file; flush creates immutable objects; remote upload handles whole files. The costs reappear as layer overlap, reconstruction depth, background compaction, and retained history. Neon controls those costs rather than eliminating them.

For Harbor Bank, the design has a powerful consequence. The same layers can reconstruct the account page now, reconstruct it before a suspicious transfer for the `investigation` branch, and provide the initial state of `risk-model-test`. Creating either branch need not copy a heap file. It can name an ancestor LSN and reuse the same immutable page history until the child writes its own versions.

The 11:07 zone loss demonstrates a second consequence. The local layer cache on the attached `az-a` Pageserver can disappear without becoming the definition of the database. A Pageserver in `az-b` or `az-c` loads the authoritative remote index and available layers, then fills the newer interval from safekeeper WAL. Attachment generations fence the old process if `az-a` was partitioned rather than destroyed. Reads resume only after attachment and catch-up, so this recovery design protects history without promising zero RTO.

## Source trail

- [`pageserver/src/tenant/storage_layer/inmemory_layer.rs`](../pageserver/src/tenant/storage_layer/inmemory_layer.rs) implements append-only ephemeral values and their in-memory index.
- [`delta_layer.rs`](../pageserver/src/tenant/storage_layer/delta_layer.rs), [`image_layer.rs`](../pageserver/src/tenant/storage_layer/image_layer.rs), and [`layer_desc.rs`](../pageserver/src/tenant/storage_layer/layer_desc.rs) define persistent layer formats and coverage.
- [`pageserver/src/tenant/layer_map.rs`](../pageserver/src/tenant/layer_map.rs) implements current key/LSN coverage search.
- [`pageserver/src/tenant/timeline.rs`](../pageserver/src/tenant/timeline.rs) contains vectored reconstruction, ancestor descent, and final page reconstruction.
- [`pageserver/src/walredo.rs`](../pageserver/src/walredo.rs) and [`docs/pageserver-walredo.md`](../docs/pageserver-walredo.md) describe WAL redo and isolation.
- [`docs/rfcs/014-storage-lsm.md`](../docs/rfcs/014-storage-lsm.md) gives the original immutable-LSM rationale; implementation details and sizes have evolved since the RFC.

Next: [Chapter 10, “The Read Path: Reconstructing a Page at an LSN.”](10-the-read-path.md)
