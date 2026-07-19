# 13. Object Storage and Crash Consistency

Several hours after `transfer-742`, the Pageserver has compacted its recent L0 files into key-partitioned deltas and perhaps created a new image for the accounts range. Those files exist on a Pageserver disk, but Harbor Bank cannot base long-term durability on the continued existence of that machine or its availability zone. They must become an unambiguous, recoverable state in the regional object store.

Uploading files is the easy part. The hard part is answering “which files constitute the timeline?” while uploads, compaction, garbage collection, crashes, and tenant migration happen concurrently. An object-store bucket is not a transactional filesystem directory. Neon creates a small transactional boundary of its own: immutable layer objects plus an authoritative `IndexPart`.

## The index defines reality

Each timeline has a [`RemoteTimelineClient`](../pageserver/src/tenant/remote_timeline_client.rs). Remote paths mirror tenant-shard and timeline identity, and layer paths include the layer's logical name, source shard, and attachment generation. Alongside the layers is a generation-suffixed `index_part.json` object.

[`IndexPart`](../pageserver/src/tenant/remote_timeline_client/index.rs) contains the map of live layer names to file metadata, including file size, generation, and shard identity. It also contains serialized timeline metadata—durable and GC positions, ancestry, and PostgreSQL version—plus lifecycle and migration state such as deletion, archival, lineage, GC blocking, and GC-compaction progress.

The governing rule is stronger than “the index helps find files”:

> A remote layer object is part of a timeline only if the selected authoritative `IndexPart` references it.

An unreferenced object may physically consume bytes, but it cannot silently enter page reconstruction. Conversely, every referenced layer must already exist. This rule avoids issuing an object-store `LIST` for every page lookup and turns a multi-file directory state into one catalog snapshot. Attachment may still list tenants or timelines as part of discovery; ordinary layer membership and reads come from the index.

Local Pageserver storage has a corresponding role. It is staging for newly produced layers and a cache for remotely published layers. It is not the final catalog. On restart, a matching local file can save a download, but a local-only layer absent from the authoritative remote index is cleaned up and its work must be repeated.

## Publishing a new layer set

Suppose compaction replaces old account-range layers `A` and `B` with new layers `C` and `D`. The remote transition must occur in this order:

```text
1. PUT C and D
2. PUT a new IndexPart: add C,D; remove A,B
3. DELETE A and B later
```

At every boundary, the selected index is readable:

```text
before step 2: index -> A,B       C,D may exist but are invisible
after step 2:  index -> C,D       A,B may exist but are invisible
after step 3:  index -> C,D       old physical objects are gone
```

The unsafe orders are instructive. Publishing the index before `C` and `D` would create references to missing objects. Deleting `A` and `B` before the new index becomes durable would break the old catalog. Neon instead tolerates extra unreferenced objects because a leak costs space, while a missing referenced object can lose data.

`RemoteTimelineClient::schedule_compaction_update` expresses this transition. It first schedules output layer uploads, mutates the desired index to add outputs and unlink inputs, then schedules the metadata upload. Whole-layer GC uses the same unlink-before-delete principle. New layers are immutable, so readers and retry logic never depend on safely overwriting an existing physical incarnation.

The upload queue internally parallelizes independent operations. Layer uploads for different objects can proceed together; index uploads and explicit barriers constrain operations that conflict. [`UploadOp::can_bypass`](../pageserver/src/tenant/upload_queue.rs) defines which tasks may pass one another. To its caller the important contract remains sequential: schedule dependencies in safe order, and the queue preserves them while exploiting safe parallelism.

## Dirty, clean, projected, and visible

While operations are in flight, the client tracks more than one catalog view. The **dirty** `IndexPart` is the desired state after everything already scheduled. It lets a later scheduling call build on earlier changes even when their uploads have not finished. The **clean** state is the most recently completed index upload. The queue itself is in memory and is not a durable journal.

When an index upload completes, its metadata's durable position becomes the **projected remote-consistent LSN**. From this Pageserver's queue, the necessary layers and index are now in remote storage. That result is still not immediately safe to tell safekeepers during migration or split brain.

The client sends the update through the [`DeletionQueueClient`](../pageserver/src/deletion_queue.rs) with its attachment generation. Only after that generation is validated does the corresponding slot become the **visible remote-consistent LSN**. Safekeepers receive the visible value and may use it when calculating WAL-removal horizons.

This extra validation closes a dangerous loop. If a stale Pageserver could advertise remote progress from an obsolete catalog, safekeepers might remove the only WAL capable of rebuilding the active generation. Upload completion proves object existence; generation validation proves authority.

## Attachment generations fence stale writers

When the storage controller attaches a tenant shard to a Pageserver, it assigns an attachment generation. The [`Timeline`](../pageserver/src/tenant/timeline.rs) copies that generation immutably for its lifetime. Remote layer keys and index keys include the generation suffix.

Imagine PS-1 pauses while holding generation 41. The tenant moves to PS-2 in generation 42, which loads the latest usable prior index and continues ingesting. PS-1 later wakes and completes an upload. Because physical layer and index keys are generation-qualified, it does not overwrite PS-2's generation-42 objects. Future attachment chooses the appropriate catalog lineage rather than merging every object found in the prefix.

Namespacing writes is only half of fencing. A stale generation must also be prevented from deleting shared older-generation objects that the active catalog still references. Remote deletions flow through generation validation. Multi-attachment migration modes can suppress deletion and visible remote-LSN advancement until authority is clear. A stale process may create orphan objects; it must not remove live state or authorize premature WAL loss.

Attachment generation is unrelated to the safekeeper WAL term and safekeeper membership generation. The WAL term fences compute writers. Membership generation defines the voter set. Attachment generation fences Pageserver effects in remote storage. Similar words guard different state machines.

## Crash recovery by choosing one catalog

The upload queue is intentionally not persisted. On attach or restart, [`TenantShard::timeline_init_and_sync`](../pageserver/src/tenant.rs) initializes a new remote client from the downloaded `IndexPart` and calls `Timeline::load_layer_map`. Reconciliation treats the remote index as authority.

For each referenced layer, a matching local file with expected metadata becomes a resident layer. If no matching local file exists, the layer enters the map as evicted and can be downloaded on demand. A bad or local-only file is removed. Files “from the future,” beyond the selected durable position, are also dismissed. Only after all timelines are prepared does the tenant become active and start WAL receivers, GC, and compaction.

This design makes crash points easy to classify:

| Crash point | Recovery result |
|---|---|
| Before a new layer upload completes | Old index remains authoritative; redo the production work. |
| After layers upload but before their index upload | New objects are orphans; old index remains authoritative. |
| After the new index but before old-object deletion | New index is authoritative; old objects are harmless garbage. |
| During or after deletion | New index never references the deleted inputs, so recovery is unchanged. |

For Harbor Bank, losing a just-created account image before index publication means compaction must recreate it. It does not mean an acknowledged `transfer-742` is lost: the previous indexed layers remain valid, and recent unmaterialized WAL remains protected by the safekeeper quorum according to the last visible remote-consistent LSN.

The local `disk_consistent_lsn` can therefore appear to retreat across a crash if local work never reached the remote index. That is acceptable. It was a local replay boundary for one process, not a promise that another attachment could observe the same catalog. The authoritative remote state plus retained WAL defines recovery.

## On-demand download and cache locality

An attached timeline need not download every referenced layer before becoming useful. `IndexPart` supplies logical descriptors, so the layer map can contain remote layers. A read that selects one asks the layer-file manager to make it resident through the download path in [`remote_timeline_client/download.rs`](../pageserver/src/tenant/remote_timeline_client/download.rs). Once local, the immutable file can serve later reads until eviction.

This separation is crucial for large tenants and scale-to-zero. Startup cost can be proportional to metadata rather than total database bytes, while hot working-set layers become local through demand or heatmap-driven warming. It also explains why deleting every remote object absent from the local directory would be catastrophic: absence may mean “not downloaded yet,” not “obsolete.” Only the authoritative index and ordered deletion protocol may establish obsolescence.

Remote storage is thus the durable backing store, not the synchronous page service. Normal reads are expected to benefit from local cache, and page reconstruction can span several layers. A cold miss can require object I/O, but no bucket-wide scan is needed to discover the relevant file.

## Outages, retries, and finite buffers

Remote operations retry indefinitely with exponential backoff until cancellation. During a transient outage, the Pageserver can continue ingesting and can often serve from local state. Safekeeper quorum commits likewise need not wait for an object-store PUT. The projected and visible remote-consistent LSNs stop advancing, however, so safekeeper WAL removal stops and unuploaded Pageserver state grows.

This behavior turns a remote outage from an immediate commit outage into a capacity problem. Local Pageserver space, safekeeper WAL space, upload-queue depth, and configured backpressure determine how long the system can absorb it. Saying “object storage is off the commit path” must not be shortened to “object storage availability never affects writes.” Finite queues eventually connect the layers.

An indefinite retry also does not guarantee that a process survives long enough to finish. If it crashes, the volatile queue disappears. Recovery reschedules work implied by the authoritative catalog and WAL; unreachable uploaded objects may wait for a scrubber. The design deliberately prefers redo and leaks over a second local transaction log for remote file operations.

## Durable lifecycle flags

`IndexPart` catalogs more than layers because timeline lifecycle must survive the same crashes. Branch metadata is uploaded before branch creation reports success. Archival state is an index update. Timeline deletion uses a durable deleted marker before asynchronous cleanup, allowing a restarted flow to finish removing data without resurrecting the timeline. GC-compaction state also persists in the index so maintenance does not infer progress from a random set of files.

These fields turn object storage into a small metadata control point for each timeline. They do not make multi-timeline operations one atomic object-store transaction; the code orders those workflows explicitly. The unit of catalog crash consistency is one timeline index.

## The durable chain completed

We can now finish `transfer-742`'s storage journey:

```text
safekeeper commit_lsn
    -> Pageserver last_record_lsn
    -> Pageserver disk_consistent_lsn
    -> projected remote-consistent LSN
    -> generation-validated visible remote-consistent LSN
    -> safekeeper WAL may eventually be removed
```

Each arrow replaces one recovery dependency with a stronger one. Before ingestion, the Pageserver needs WAL. Before local flush, it needs WAL after a process crash. Before remote publication, it needs WAL after loss of the Pageserver machine. After visible remote publication, the object catalog and immutable layers can recover the history without that old safekeeper segment.

The central lesson is not merely that Neon stores files in S3-compatible storage. It is that Neon builds a crash-consistent catalog protocol around an object store: immutable objects carry bulk history, a small index defines membership, ordered publication preserves old or new validity, and generations decide who may make destructive claims.

## Source trail

- [`pageserver/src/tenant/remote_timeline_client.rs`](../pageserver/src/tenant/remote_timeline_client.rs) defines remote layout, scheduling, retry, completion, and crash recovery contracts.
- [`remote_timeline_client/index.rs`](../pageserver/src/tenant/remote_timeline_client/index.rs) defines the authoritative `IndexPart` and layer metadata.
- [`pageserver/src/tenant/upload_queue.rs`](../pageserver/src/tenant/upload_queue.rs) implements operation barriers and safe parallelism.
- [`pageserver/src/deletion_queue.rs`](../pageserver/src/deletion_queue.rs) validates generations for deletion and visible remote-consistent progress.
- [`pageserver/src/tenant.rs`](../pageserver/src/tenant.rs) and [`timeline.rs`](../pageserver/src/tenant/timeline.rs) implement attach-time reconciliation and layer-map loading.
- [`docs/rfcs/025-generation-numbers.md`](../docs/rfcs/025-generation-numbers.md) and [`027-crash-consistent-layer-map-through-index-part.md`](../docs/rfcs/027-crash-consistent-layer-map-through-index-part.md) explain the fencing and catalog designs.
- [`test_runner/regress/test_pageserver_crash_consistency.py`](../test_runner/regress/test_pageserver_crash_consistency.py), [`test_pageserver_generations.py`](../test_runner/regress/test_pageserver_generations.py), and [`test_remote_storage.py`](../test_runner/regress/test_remote_storage.py) exercise the failure boundaries.

Next: [Chapter 14, “Sharding, Placement, and Migration.”](14-sharding-placement-and-migration.md)
