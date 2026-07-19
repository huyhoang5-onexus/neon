# 90. Glossary

This glossary uses the meanings in repository commit `8f60b04d`. It is deliberately stricter than casual product language. When a term differs between PostgreSQL, Neon storage, and older design documents, the distinction is part of the definition.

## Identity and lifecycle

| Term | Meaning in this book |
| --- | --- |
| **Tenant** | The top-level storage isolation identity, represented by `TenantId`. A tenant contains timelines and a whole PostgreSQL cluster on each timeline; it is not one SQL database. |
| **Project** | A user-facing/product ownership term used in some Neon material. It is often near the tenant boundary, but source-level claims should use the concrete `TenantId` scope. |
| **Timeline (Neon)** | The durable storage identity of one branch, represented by `TimelineId`. It can name an ancestor timeline and an ancestor LSN. It is not a PostgreSQL WAL timeline. |
| **Branch** | A user-facing name and lineage for a Neon timeline. Branch creation initially persists ancestry rather than copying all data. Branch and timeline are often used informally as synonyms, but names can change while IDs remain stable. |
| **Point-in-time recovery (PITR)** | Select a retained historical LSN, often by mapping a timestamp to commit history, and create a new branch from it. Neon does not rewind the production branch in place, and deleted history cannot be restored by lengthening policy later. |
| **Ancestor** | The parent Neon timeline from which a child inherits history. Inherited reads are clamped at `ancestor_lsn`. |
| **Endpoint** | The service identity to which clients connect. It binds connection and lifecycle policy to a tenant timeline and can outlive any one running compute. |
| **Compute** | A running patched PostgreSQL instance supervised by `compute_ctl`. It executes SQL and owns disposable local runtime state, not the authoritative permanent page history. |
| **Primary compute** | The one compute permitted to extend a timeline's WAL history under the active safekeeper term. |
| **Replica compute** | A physical standby that consumes WAL from safekeepers and requests pages at its replay LSN. It is not another writer. |
| **Static compute** | A compute fixed to an explicit historical LSN, normally protected by an LSN lease. |
| **Tenant shard** | A tenant plus a `ShardIndex`. It owns a subset of relation-page keys and required replicated or shard-zero metadata. |
| **Shard number / count** | The zero-based member and total cardinality of a tenant's storage-shard layout. A legacy unsharded value is distinct from a modern count of one. |
| **Stripe** | A contiguous run of relation blocks kept together for locality before the mapping spreads stripes across shards. The default size is configuration and version dependent. |
| **Node** | A registered pageserver or safekeeper process identity. It is not a tenant, timeline, or endpoint. |
| **Availability zone (AZ)** | Independently powered and networked failure domain within one cloud region. In the book's scenario, `az-a`, `az-b`, and `az-c` must not share the failure whose loss the topology claims to tolerate. |
| **Failure domain** | Set of components likely to fail together, such as one host, rack, availability zone, region, credential, or provider service. Three processes in one failure domain do not provide three-domain availability. |
| **Failover** | Move service authority and routing away from a failed or isolated component or zone. In Neon this is a sequence—quorum history selection, storage attachment, compute replacement, and client rerouting—not one atomic switch. |
| **Location** | The pairing of a tenant shard with a pageserver node plus its location configuration. |
| **Attachment** | A location authorized to ingest and serve a tenant shard. More detailed modes control remote writes and deletions during migration overlap. |
| **Secondary location** | A non-active pageserver location that maintains a warm cache of remote layers to shorten migration or failover recovery. It is not a PostgreSQL standby. |
| **Archive / offload** | A timeline lifecycle that evicts active local pageserver state while retaining remote durable data and lightweight metadata. Restoring service can require downloads and WAL catch-up. |
| **Detach tenant** | Remove a tenant-shard location from a pageserver. This is different from detaching a timeline from its ancestor. |
| **Detach ancestor** | Materialize inherited history needed by a child and sever its lineage dependency. |

## PostgreSQL storage and recovery

| Term | Meaning in this book |
| --- | --- |
| **PostgreSQL cluster** | One PostgreSQL server installation and its collection of databases, normally associated with one `PGDATA`. It is not necessarily a distributed cluster. |
| **Database / schema** | A client connects to one database inside a PostgreSQL cluster. Schemas are namespaces inside that database for tables, functions, and other objects. |
| **Row** | The logical SQL record an application sees. Its values can be represented by different physical heap tuples over time. |
| **Heap** | PostgreSQL's ordinary, unordered table storage. “Heap” here is a collection of pages, not the binary-heap algorithmic data structure. |
| **Tuple** | A physical record. A heap tuple is one stored version of a logical row; an index tuple holds index data and a reference toward a heap tuple. |
| **Tuple identifier (TID/CTID)** | Physical `(block number, item number)` address of a heap tuple version. It can change over a row's lifetime and is not an application identity. |
| **Block / page** | PostgreSQL's fixed-size storage unit, normally 8 KiB. “Block” often names its numeric address; “page” often names its contents. |
| **Relation** | PostgreSQL's broad catalog category for table-like objects. In storage chapters it means a block-backed heap, index, TOAST table, or similar object identified by tablespace, database, and relation-file numbers; an ordinary view has no heap of its own. |
| **Relation fork** | Parallel numbered block address space belonging to one relation: main data, free-space map (`fsm`), visibility map (`vm`), or unlogged initialization (`init`) data. It is not a source-code fork, process `fork()`, or Neon branch. |
| **PostgreSQL source-code fork** | Neon's maintained patched PostgreSQL trees. “Fork” here describes software lineage, not a relation fork or database branch. |
| **Neon PostgreSQL distribution** | Matched build of a supported Neon-patched PostgreSQL major version and its Neon integration modules. It remains PostgreSQL, but its server binary is not interchangeable with an unmodified public-package server. |
| **Hook** | Deliberate callback or replaceable function table through which PostgreSQL lets another module participate in an internal operation. Upstream provides many hooks; Neon's source fork exposes additional ones where the normal extension API is insufficient. A hook is an in-process API, not a network webhook. |
| **Shared-preload library** | Native module named in `shared_preload_libraries` and loaded during postmaster startup, early enough to reserve shared memory, register workers, and install hooks. Neon uses `neon.so` this way. |
| **SQL extension** | Versioned control and SQL scripts installed into one database with `CREATE EXTENSION`. Neon's SQL extension exposes functions and views backed by `neon.so`; creating those catalog objects is distinct from preloading the library for cluster-wide storage behavior. |
| **Storage adapter / shim** | Neon's in-process `smgr` adapter deliberately redirects permanent relation operations through the page-service protocol. It is not a transparent FUSE, `LD_PRELOAD`, or network-filesystem shim that can turn any unmodified PostgreSQL binary into a Neon compute. |
| **Free-space map (FSM)** | Compact sidecar fork estimating free room in heap pages so inserts can find a candidate without scanning the whole relation. It contains no copy of the rows. |
| **Visibility map (VM)** | Sidecar fork recording heap pages whose tuples are all visible to everyone or all frozen. VACUUM maintains it; index-only scans and later vacuum work use it. |
| **TOAST** | PostgreSQL mechanism that compresses or moves oversized column values into a companion table so an ordinary heap tuple can fit on a page. |
| **Buffer manager** | PostgreSQL subsystem that pins and caches pages in `shared_buffers`, coordinates concurrent access, and schedules dirty-page writes. |
| **Pin** | Short-lived hold preventing a shared-buffer slot from being evicted while a worker uses it. It is not by itself the content lock. |
| **Dirty page / buffer** | Cached page whose bytes have changed since its durable materialized version. WAL can make the change recoverable before the page itself is written. |
| **Storage manager (smgr)** | PostgreSQL abstraction for relation storage operations. Neon's patched hooks choose remote-aware behavior for permanent relations. |
| **`md` storage** | PostgreSQL's standard magnetic-disk/file-backed storage manager, still used for applicable local data in compute. |
| **Shared buffers** | PostgreSQL's authoritative in-process page cache while a compute runs. A hit does not call Neon storage. The cache is lost with compute. |
| **Local File Cache (LFC)** | Neon's disposable compute-side cache of remote relation pages. It improves reads and can be prewarmed, but errors may disable it and it is never the durability authority. |
| **Prefetch ring** | Backend-local bounded state that issues asynchronous page requests before demand reads and associates responses with buffer identities and LSNs. |
| **MVCC** | PostgreSQL multi-version concurrency control for logical tuple visibility. It is separate from Neon's physical page versions across LSNs. |
| **Transaction ID (XID)** | Finite, wraparound-aware number stamped into tuple headers and transaction-status state. It identifies a transaction for visibility decisions; it is not a timestamp. |
| **Snapshot** | Visibility boundary describing which transactions a query may observe. It is not a copy of all rows and is not equivalent to an LSN. |
| **Dead tuple** | Old physical row version that no relevant snapshot can see. It occupies space until VACUUM makes that space reusable. |
| **VACUUM** | PostgreSQL maintenance that proves dead tuples are no longer needed, reclaims their heap/index space for reuse, maintains maps, and freezes old XIDs. It is distinct from pageserver GC. |
| **Autovacuum** | Background PostgreSQL launcher/workers that schedule VACUUM and ANALYZE from table activity and transaction-age thresholds. It remains essential on Neon. |
| **Freeze** | Convert sufficiently old tuple transaction metadata into a permanent visibility fact so XID wraparound cannot make ancient tuples appear to belong to future transactions. Unrelated to freezing a pageserver layer. |
| **SLRU** | Family of small specialized paged stores with their own caches and segment files. `pg_xact` acts like the transaction-result register; multixact and other SLRUs hold related facts. Some paths bypass ordinary relation smgr. |
| **Command ID** | Ordinal of a command within one transaction, used in PostgreSQL visibility rules to order that transaction's own effects. It is not the transaction ID. |
| **WAL** | PostgreSQL write-ahead log: the ordered physical change stream that must be durable before changed pages become the only durable representation. |
| **WAL record** | One atomic recovery action in the WAL stream. A record can affect multiple pages and can contain deltas or full-page images. |
| **Full-page image (FPI)** | A complete page included in WAL, commonly on the first change after a PostgreSQL checkpoint, to make redo safe from torn-page state. |
| **Torn page write** | Crash or storage failure leaves only part of a page update durable. WAL full-page images let recovery replace the inconsistent page before later redo. |
| **LSN** | Log Sequence Number, a 64-bit byte position in WAL shown as hexadecimal `HIGH/LOW`. It orders log progress; it is not time. |
| **PostgreSQL checkpoint** | A recovery boundary created by PostgreSQL's checkpointer after writing sufficient dirty state and emitting checkpoint WAL. Not a pageserver flush. |
| **Pageserver checkpoint** | Older shorthand for freezing and flushing accumulated pageserver history into durable layers. It does not mean PostgreSQL produced a checkpoint record. |
| **Base backup** | A consistent bootstrap image paired with WAL. Neon's normal pageserver basebackup is slim and omits permanent relation contents that compute fetches on demand. |
| **WAL redo** | Applying WAL records to an older page image to obtain a later image. Pageserver uses Rust handling for some records and a sandboxed PostgreSQL subprocess for PostgreSQL-specific redo. |
| **PostgreSQL WAL timeline** | PostgreSQL's numeric history identifier after promotion/recovery. It is unrelated to a Neon `TimelineId`. |
| **Physical replication** | Replication of WAL and physical database state. A Neon replica consumes WAL even though relation-page misses can be served remotely. |
| **Logical replication** | Decoding database changes into logical operations for publications/subscriptions. It needs persistent slot, snapshot, origin, and WAL access that Neon makes reconstructible. |

## Consensus and WAL service

| Term | Meaning in this book |
| --- | --- |
| **WAL proposer / walproposer** | PostgreSQL background worker that elects a consensus term, streams locally flushed WAL to safekeepers, and reports quorum progress as synchronous-replication acknowledgement. |
| **Safekeeper** | One acceptor and WAL-storage node in the replicated WAL service. It stores many tenant timelines. It is not a page replica. |
| **WAL service** | The logical service formed by a configured safekeeper membership for durable recent WAL, writer fencing, streaming, and retention. |
| **Quorum** | A majority of the active voter configuration. With three voters it is two. Commit depends on quorum progress, not every member. |
| **Term** | Monotonic consensus ballot for a tenant timeline. It fences old proposers and orders WAL histories. Older documents may call a related idea an epoch. |
| **Term history** | Ordered term-start positions describing which consensus term owns each WAL interval. Recovery uses common history rather than choosing the longest byte stream blindly. |
| **Membership generation** | Version of the safekeeper voter configuration. It is separate from WAL term and pageserver attachment generation. |
| **Joint configuration** | Transitional membership whose quorum rules overlap old and new voter sets during safe safekeeper replacement. |
| **Flush LSN (safekeeper)** | Highest WAL position durably flushed on that one safekeeper. It can be ahead of cluster commit because of an uncommitted tail. |
| **Commit LSN (safekeeper/proposer)** | Highest WAL prefix established as committed by the quorum rule and propagated by the proposer. This releases normal synchronous commit waiters. |
| **Term-start LSN** | Position at which WAL for the current consensus term begins. It participates in the rule preventing old-term tails from being committed without a current-term entry. |
| **Backup LSN** | Safekeeper progress through which raw WAL has been uploaded to configured remote backup storage. |
| **Peer horizon LSN** | Retention input protecting WAL needed for safekeeper peer recovery. |
| **WAL removal horizon** | Conservative minimum position below which segments are no longer required by pageserver remote consistency, WAL backup, peers, senders, or local recovery. |
| **VCL / RestartLSN** | Historical protocol terms used in older safekeeper documentation. VCL was a selected complete volume position; RestartLSN described an all-member prefix. Current source should be read in terms of term history, membership, flush, and commit positions. |

## Pageserver progress

| Term | Meaning in this book |
| --- | --- |
| **Last received LSN** | WAL-receiver progress indicating data arrival. Receipt alone does not say a complete record's key changes are published. |
| **Last record LSN** | End of the last complete WAL record decoded and atomically installed into a pageserver timeline. Reads can be served through it even before layer flush. |
| **Disk-consistent LSN** | Local pageserver crash-recovery boundary through which durable layer state is guaranteed. Later ingested history may need replay after a crash. |
| **Projected remote-consistent LSN** | Upload queue's current-generation projection of remote progress after scheduled work. It is not automatically safe for outside deletion decisions. |
| **Visible remote-consistent LSN** | Remotely published progress made externally trustworthy after the required index ordering and active attachment-generation validation. |
| **Initdb LSN** | First valid bootstrapped history point for a timeline. Operations before it are invalid. |
| **Ancestor LSN** | Point through which a child inherits its ancestor. Parent history after it is invisible to the child. |
| **GC cutoff** | LSN before which policy may remove history, subject to branches, images, leases, standbys, and other retention obligations. Planned and applied cutoffs can differ. |
| **LSN lease** | Time-bounded promise protecting an exact historical point from GC, used for static computes and operations that need stable old history. |
| **Standby horizon** | Position a replica reports or storage tracks to retain page history needed by lagging physical replay. |
| **Image-consistent LSN** | Progress associated with sufficient image coverage for operations that need a materialized base without deeper history. |

## Pageserver storage

| Term | Meaning in this book |
| --- | --- |
| **Key** | Neon's logical storage address for a PostgreSQL relation block or metadata item. The pageserver treats it as the first axis of versioned storage. |
| **Key–LSN plane** | Conceptual two-dimensional space whose X axis is storage key and Y axis is history position. Layer files cover rectangles or snapshots in this space. |
| **Value** | A page image, WAL redo record, tombstone, or metadata payload stored for a key at an LSN. |
| **Page image** | Complete bytes of one PostgreSQL page at an LSN. A WAL full-page image carries such a page inside WAL; an image layer contains complete values for many keys at one LSN. |
| **Materialize** | Compute a complete key/page state from a base plus later redo and optionally store it as an image. In ancestry detach it can also mean making inherited history child-owned. It does not imply copying the whole database or a SQL materialized view. |
| **Layer** | Pageserver storage unit covering keys and history: a mutable open layer, frozen layer awaiting flush, or immutable persistent delta/image file. It is not a PostgreSQL relation file. |
| **LSM-like** | Append recent versions into new runs, seal immutable files, and compact them later to control lookup cost. Neon's key-by-LSN history and redo/image rules make it more specialized than a generic key-value LSM tree. |
| **Open / in-memory layer** | Mutable newest layer receiving ingested values. In current code its values are backed by an append-only ephemeral file; “in-memory” does not mean every byte resides only in RAM. |
| **Frozen layer** | An open layer closed at an exclusive end LSN and waiting to be flushed into persistent immutable form. |
| **Ephemeral file** | Local append-only backing file for recent layer values. It is not an authoritative remote layer and can be reconstructed from retained WAL. |
| **Persistent layer** | Immutable local/remote layer described by a key range and an LSN range or snapshot LSN. |
| **Delta layer** | Immutable collection of page images and/or WAL records over a key range and LSN interval. A missing key means “no change here,” not necessarily nonexistence. |
| **Image layer** | Immutable complete snapshot of a key range at one LSN. Missing coverage inside its declared range proves absence at that point. |
| **L0 layer** | Recent delta layer spanning the full key range for its shard, typically created by flushing a frozen layer. L0s overlap by key and accumulate along LSN. |
| **L1 layer** | Delta layer partitioned into narrower key ranges by compaction, reducing overlap and unnecessary reads/downloads. The level is inferred from coverage rather than a generic multi-level counter. |
| **Layer map** | Timeline index of open, frozen, and historic layer coverage. Current historic lookup uses persistent coverage trees versioned by LSN, not the vector described in old docs. |
| **Layer fringe** | Read traversal worklist containing intersecting layers and unresolved key/LSN regions during vectored reconstruction. |
| **Freeze / flush** | Close the mutable layer, write a persistent L0 layer, replace map state, advance local durability, and schedule remote publication. |
| **Compaction** | Rewrite live layer entries into a more efficient physical organization. It is not automatically garbage collection. |
| **Image creation** | Materialize full key-range values at an LSN to bound future redo and permit older deltas to become collectible. |
| **Garbage collection (GC)** | Unlink whole layers whose history is obsolete and covered according to retention and branch rules. |
| **GC compaction** | Rewrite partly live bottom layers so obsolete versions trapped inside them can be physically removed. |
| **Read amplification** | Number of layer/index/I/O operations required to reconstruct requested values. Compaction and images reduce it at other costs. |
| **Write amplification** | Extra bytes read and rewritten by compaction, image creation, upload, and sharding beyond incoming logical data. |
| **Space amplification** | Physical retained bytes beyond the current logical database, including history, overlaps, branches, and temporary compaction outputs. |
| **Page cache (pageserver)** | Cache of layer-file pages used by pageserver I/O. It is separate from PostgreSQL shared buffers and compute LFC. |

## Remote storage and control

| Term | Meaning in this book |
| --- | --- |
| **Remote storage** | Object storage implementation used for durable immutable layers, indices, and optionally raw WAL. Backends include S3-compatible, Azure, and local filesystem for tests; production semantics depend on the chosen service. |
| **`IndexPart`** | Authoritative remote manifest for one timeline, naming live layers and carrying timeline metadata and progress. Existence of an unindexed object does not make it live. |
| **Remote timeline client** | Pageserver per-timeline state machine that schedules layer uploads, index publication, downloads, and remote-consistency updates. |
| **Upload queue** | Ordered dependency queue that ensures referenced layer objects exist before a new index becomes authoritative. It is reconstructed rather than relied on as the durable catalog. |
| **Attachment generation** | Storage-controller-issued version of a tenant-shard pageserver attachment. It namespaces remote objects and gates deletion/visible progress to fence stale writers. |
| **Fencing** | Change authority so operations from an old term or generation are rejected at protected boundaries. Like changing a door lock, it invalidates an old key without necessarily stopping its holder; a stale process may continue running or create harmless orphans where enforcement does not apply. |
| **Deletion queue** | Deferred remote deletion machinery that waits for index unlinking and generation validation. Failed validation can leak safely rather than delete unsafely. |
| **Orphan object** | Remote object no authoritative index references. It is invisible database state but consumes storage until scrubbed. |
| **Storage scrubber** | Offline/operational tooling that checks remote consistency and can identify or clean orphaned objects under controlled rules. |
| **Heatmap** | Description of recently useful or likely-hot layers published by an attached pageserver so secondary locations can warm their caches. |
| **Storage controller** | Service that places tenant shards, fronts shard-aware management APIs, issues generations, and reconciles locations, migrations, and node health. |
| **Intent state** | Storage controller's desired placement/configuration for a tenant shard. |
| **Observed state** | What pageserver and safekeeper nodes report or actually run, compared with intent by reconcilers. |
| **Reconciliation** | Idempotent process of making observed state converge on intent after API calls, failures, or restarts. |
| **Storage broker** | Stateless-ish gRPC pub/sub discovery service through which safekeepers advertise and pageservers discover WAL sources. It is not a durable catalog. |
| **Local control plane / `neon_local`** | Developer and test process manager under `control_plane/`. It is suitable for a workstation lab, not a production hosted control plane. |
| **Hosted control plane** | External service layer responsible for product metadata, compute provisioning, suspend policy, and broader orchestration. Its complete implementation is outside this repository. |

## Protocols, security, and operations

| Term | Meaning in this book |
| --- | --- |
| **libpq protocol** | PostgreSQL frontend/backend wire protocol. Neon reuses it for clients and historically for page and WAL subprotocols. |
| **Pagestream** | Compute-to-pageserver request/response protocol for relation existence, size, page-at-LSN, database size, and related operations. V2/V3 run over PostgreSQL `COPYBOTH`; a gRPC page service also exists. |
| **`COPYBOTH`** | PostgreSQL protocol mode permitting bidirectional streaming, used to carry pagestream messages on a connection. |
| **gRPC page service** | Newer pageserver API for streaming/batched page requests. It coexists with the libpq pagestream in this source snapshot. |
| **Interpreted WAL** | Version-aware decoded representation of PostgreSQL WAL changes sent or consumed by current pageserver ingest paths. It is not SQL logical replication. |
| **JWT scope** | Authorization claim restricting component management APIs to tenant or service roles. Authentication and TLS configuration are separate concerns. |
| **WAL-redo sandbox** | Per-tenant PostgreSQL subprocess constrained with seccomp and pipes so malformed tenant WAL cannot directly access the pageserver filesystem or network. |
| **Backpressure** | Intentional slowing of foreground WAL generation or layer rolling when downstream ingest, flush, compaction, or remote progress exceeds configured lag/capacity bounds. |
| **Circuit breaker** | Guard that stops repeatedly failing maintenance from consuming unbounded work and surfaces a degraded state requiring recovery or operator action. |
| **Logical size** | Current PostgreSQL-visible data size derived from relation and metadata state, independent of retained history. |
| **Physical size** | Actual bytes occupied by a location or remote objects, including layers, history, and amplification. Precise metric scope must be stated. |
| **Synthetic size** | Model used to attribute shared branch history and estimate billed storage without charging every branch for every shared ancestor byte. |
| **LSN telescope** | Operational view comparing compute, safekeeper, pageserver ingest, local flush, and remote visibility positions for the same tenant timeline. It is a diagnostic pattern, not a source type. |
| **Failpoint** | Named source hook enabled in testing builds to pause or fail a precise operation, allowing integration tests to exercise crash and race boundaries. |
| **NeonEnv** | Python test fixture representing a local cloud-in-a-box with configured storage, compute, broker, controller, and optional remote storage components. |
| **Recovery point objective (RPO)** | Maximum data loss accepted for a defined disaster. Neon's zero-RPO target for acknowledged commits is conditional on quorum fsync, safe membership, and preserving the surviving history. |
| **Recovery time objective (RTO)** | Target time to restore an acceptable service level. Detection, placement, WAL catch-up, downloads, compute start, and capacity all contribute. |
| **High availability (HA)** | Ability to continue or restore service within an explicit failure set and time objective. It is not identical to durability: acknowledged data can be safe while sessions are down and a replacement compute is starting. |

## Words to qualify

**Durable** is incomplete without naming the failure set. “Quorum-durable WAL” and “published in remote layer storage” are different claims. **Latest** is incomplete without a component and viewpoint. **Committed** normally means safekeeper-quorum commit for foreground PostgreSQL, not remote pageserver publication. **Stateless** means compute-local state is not authoritative for permanent database history, not that the process has no local state. **Replica** needs a prefix: PostgreSQL read replica, safekeeper voter, pageserver secondary, and object copy have different behavior. **Generation** always needs one of WAL term, membership generation, or attachment generation.

**Cluster** can mean one PostgreSQL installation or the deployed ensemble of Neon services. **Fork** can mean a PostgreSQL relation address space, Neon's source-code lineage, or an operating-system operation; a Neon database divergence is called a branch. **Index** can mean a SQL index relation, an in-memory lookup over layer files, or the remote `IndexPart` manifest. **Image** can mean a complete page value, a WAL full-page image, an image layer containing many values, or a container image. Qualify each one when the context is not immediate.

Return to the [Preface and chapter map](00-preface.md), or continue to the [reference guide](91-references.md).
