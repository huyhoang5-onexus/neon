# 1. Why Neon Exists

At midnight Harbor Bank has a quiet database and a familiar operational problem. Its production PostgreSQL server owns a large data directory on an attached volume. The CPU is mostly idle, yet the machine cannot simply vanish: its memory, data files, WAL, configuration, replication slots, and recovery state belong together. During business hours, mobile transfers, balance checks, statement generation, fraud analysis, and reconciliation may demand many times the CPU. The risk team also wants a production-sized database copy to test a new model, but copying the volume would take hours and double the storage bill.

None of this means PostgreSQL is badly designed. A conventional PostgreSQL installation is an elegant answer to a different question: how can one database server execute transactions efficiently and recover its own files after a crash? Neon asks what happens if the lifecycle of SQL execution must be independent from the lifecycle of durable data.

## The useful coupling in ordinary PostgreSQL

PostgreSQL normally keeps a cluster's durable state under `PGDATA`. Table and index files hold fixed-size pages; WAL files hold the ordered recovery journal; smaller side stores record transaction outcomes and other facts needed to interpret those pages. Control files, logical replication state, prepared transactions, and object-to-file maps provide still more context. The buffer manager caches pages in shared memory, while the storage manager reads and writes their underlying files. If terms such as *heap*, *tuple*, *relation fork*, or *SLRU* are unfamiliar, that is expected: Chapter 2 opens each box and follows one row down to its bytes.

This co-location is valuable. A buffer miss can become a local file read. Dirty pages can be written in large batches. WAL and page flushing can exploit kernel and storage-device behavior. Crash recovery has an obvious starting point: read the control file, locate the latest checkpoint, and replay WAL into the local data files. A standby can reproduce the same files by consuming the WAL stream.

The coupling becomes a constraint when the compute lifecycle changes. Moving the server means moving or remounting its storage. Replacing it requires a base backup plus enough WAL to catch up, or a standby already consuming resources. Starting many copies requires many physical copies or storage-level snapshots whose semantics remain tied to volumes. Suspending the process does not eliminate the durable volume, and resuming on arbitrary hardware still requires arranging ownership of that state.

Traditional managed services automate these operations impressively, but automation does not erase their underlying unit of movement: a PostgreSQL server plus a data directory. Neon changes the unit.

## Why remote block storage is not the whole answer

The first tempting design is to place `PGDATA` on network block storage and start PostgreSQL wherever needed. This does separate the volume from the VM, but it does not make the data model branchable or the storage service aware of PostgreSQL history. One writer still owns a mutable filesystem image. Fine-grained copy-on-write depends on the volume system, historical reads depend on snapshots and WAL retention, and each active branch generally presents another complete block-device view.

There is also a latency mismatch. PostgreSQL expects random 8 KiB page access to be cheap enough for a buffer miss. Object stores offer exceptional durability and economics but are optimized for immutable objects, not tiny in-place reads and writes. A design that sends every page write synchronously to object storage would place that mismatch directly on transaction latency. A design that writes only local pages would lose the ability to discard compute.

Neon therefore separates two jobs that a local disk used to perform together. The write path needs a low-latency, replicated place to make recent WAL durable. The read path needs an indexed representation that can find or reconstruct a particular page version. Object storage can then hold immutable long-term state behind both.

## The wager: PostgreSQL is recoverable from its log

Write-ahead logging already gives PostgreSQL a compact rule: before a changed data page must be trusted, WAL describing the change must be durable. PostgreSQL uses that rule so a transaction need not fsync every dirty relation page at commit. If the server crashes, recovery replays WAL after the checkpoint.

Neon extends the time and location over which that idea is applied. A compute sends WAL to a set of safekeepers. Once a quorum has flushed the relevant position, the commit can be acknowledged. Pageservers consume that WAL and reorganize it by the pages it affects. When a compute later needs a page, a pageserver starts with an image and replays the page's later WAL records until the requested LSN. The durable database is no longer defined by one current set of mutable relation files. It is defined by enough page images and change records to reconstruct the required versions.

This is often summarized as “the database is its WAL.” Taken literally, that slogan is incomplete. Replaying an entire database's WAL from the beginning for every page read would be unusable. Neon periodically **materializes** page images—computes complete page bytes from an older image plus later redo—builds immutable delta layers, indexes them in key-by-LSN space, compacts overlapping history, and garbage-collects versions outside retention obligations. Materializing one page or key range is not copying the whole database. The more precise statement is:

> WAL is the authoritative stream of change; the pageserver continually transforms it into an indexed, materialized history of PostgreSQL pages.

That transformation is the heart of the system.

## Requirements that pull in different directions

The architecture must preserve PostgreSQL's visible behavior. SQL clients should see real PostgreSQL types, transactions, extensions, planner behavior, and wire protocol—not an imitation layered over a different database. Yet PostgreSQL was written expecting its storage manager to own local relation files. Neon therefore carries a patched PostgreSQL source-code fork and a shared-preload extension. The patches expose hooks, track page LSNs, make recovery at an arbitrary consistent position possible, and WAL-log state that a disposable compute cannot safely leave only on local disk. Chapter 5 traces those changes.

Commit latency must stay low, but acknowledged data must survive failures. Waiting for a multi-megabyte object and its manifest to reach remote storage on every commit would be costly. Safekeepers solve this short-horizon problem with replicated append-oriented WAL and a consensus term that also fences competing computes. The pageserver and object store can lag behind commit without redefining durability, as long as safekeepers retain the missing interval. This decoupling is powerful but bounded: if downstream storage remains unavailable and safekeepers fill up, backpressure must eventually reach writers.

Reads must remain correct when storage lags. Imagine that `ledger-primary` commits `transfer-742` and then loses the changed account page from both shared buffers and its local cache before the pageserver has ingested and installed the interpreted WAL effects. Returning a pre-transfer balance would violate the compute's view. The page request carries an LSN, and the pageserver waits until ingestion reaches the required position. Commit durability and page-serving readiness are intentionally separate milestones.

Historical versions must remain addressable, but history cannot grow forever. A child branch may still need its parent's old page image. A point-in-time recovery window may protect another old LSN. A lagging replica or an explicit LSN lease can create a third obligation. Garbage collection must compute the conservative intersection of those promises before deleting anything. Branching is cheap at creation time precisely because retention and later reads carry the real work.

The storage engine must serve many tenants and databases with uneven workloads. Immutable files suit object storage and crash recovery, but accumulating tiny overlapping deltas makes reads expensive. Compaction repairs read amplification at the cost of write I/O. Sharding distributes large relations while preserving useful locality. Local pageserver disks cache remote layers, which improves latency but introduces eviction and warming policy. Every convenience has a corresponding background task and pressure signal.

## High availability is a separate promise

The economic argument for separation is easy to advertise: stop idle compute, choose CPU independently of storage, and share immutable history among branches. It is incomplete. Harbor Bank needs elasticity *and* high availability. At 11:07, all of `az-a` becomes unavailable, taking `ledger-primary`, safekeeper A, and the attached pageserver with it while transfer traffic is high. What makes the successful response for `transfer-742` remain true?

Traditional PostgreSQL high availability usually maintains one or more standby servers with copies of the primary's files and WAL, then promotes a standby. Neon decomposes that standby role. Safekeepers preserve and agree on the recent WAL history. Pageservers and object storage preserve reconstructible page history. A replacement compute obtains the agreed history point and a slim bootstrap rather than inheriting one failed machine's complete data directory. The proxy and an external compute control plane reconnect clients to the replacement.

This decomposition changes failover from “which replica has the best copy of `PGDATA`?” into four narrower proofs. A safekeeper quorum must contain every acknowledged commit. A newer consensus term must reject an old writer that returns after a partition. A pageserver must be able to load an authoritative remote index and replay retained WAL through the chosen point. Finally, orchestration must start a compute with current page and safekeeper routes. The first three mechanisms are substantially visible in this repository; the complete hosted scheduler and fleet failover policy are not.

The result is strong but conditional. Harbor Bank places one of three syncing safekeepers in each of `az-a`, `az-b`, and `az-c`. When `az-a` fails, the remaining two retain quorum and the acknowledged WAL. Losing the majority would stop writes rather than choose a possibly incomplete history. Losing compute discards sessions, caches, and in-flight execution, but a transaction whose commit response was backed by the quorum is intended to survive. A dropped connection can still leave the application uncertain whether the server committed before the response vanished, so a unique idempotency key and a way to look up its outcome remain application concerns.

Nor does durable data imply zero recovery time. Storage must attach in `az-b` or `az-c`, load the authoritative remote state, and catch up from retained safekeeper WAL. External orchestration must start replacement compute in a surviving zone, and the proxy must refresh its route. Detection, reconciliation, PostgreSQL startup, and cold caches all contribute to the recovery time objective. Warm pageserver secondaries and spare compute capacity shorten the interval; they do not turn Neon into a multi-primary database. One compute remains the authorized PostgreSQL writer for a branch.

An availability-zone failure may be a partition rather than clean destruction: the old `ledger-primary` and pageserver could still be running but unreachable from the surviving majority. A newer safekeeper term must fence the old WAL proposer, and a newer pageserver attachment generation must fence stale remote-storage ownership. High availability without fencing would risk two writers turning recovery into corruption.

It is therefore more accurate to say that Neon uses separation for both elasticity **and failure containment**. Compute becomes cheap to replace because it is no longer the sole home of durable state. Safekeeper quorum protects the foreground commit promise; pageserver recovery and object storage protect the longer-lived representation; generations and terms prevent obsolete owners from silently taking authority back. Chapter 17 follows each failure boundary and distinguishes data-loss objectives from service-restoration objectives.

## What separation buys

Once durable page history no longer belongs to a compute VM, compute becomes replaceable. The control plane can choose CPU and memory independently of database size. An idle compute can stop without detaching the durable database from storage. A replacement can download a *slim* bootstrap image containing PostgreSQL's required scaffolding and then fetch relation pages on demand. The local file cache can warm naturally or from saved working-set information, but it is an optimization rather than the system of record.

History also becomes a first-class coordinate. A branch consists initially of identity and ancestry metadata: “this timeline inherits from that timeline through LSN X.” The child does not copy all ancestor layers. Its reads descend into the parent for keys it has not changed; new WAL belongs to the child. Creating a branch at a past LSN is therefore point-in-time recovery expressed as a new writable timeline. The same two-dimensional storage model—key on one axis, LSN on the other—supports both current reads and historical divergence.

Storage operations become fleet operations. A tenant shard can move from one pageserver to another because authoritative layers live in remote storage. A warm secondary can prefetch likely-hot layers. The storage controller maintains desired placements, reconciles observed state, issues attachment generations, and informs computes when routes change. Shards allow one tenant's keyspace and ingest work to span pageservers.

These capabilities do not make state disappear. They move authoritative state into specialized services and make ownership explicit. Safekeepers own recent durable WAL. Pageservers own transformation and serving work for attached tenant shards. Remote object storage owns published long-term layer state. A durable PostgreSQL database owned by the storage controller holds safety-critical generation information. The compute owns transaction execution and disposable caches. The hosted control plane, outside the complete scope of this repository, owns compute scheduling and service policy.

## What separation costs

A local buffer miss can now cross a network and, on a cold path, download an object before replaying WAL. Neon responds with shared buffers, a Local File Cache, prefetching, request batching, vectored reads, pageserver local caches, image layers, and compaction. The architecture trades the predictability of direct-attached storage for elasticity and shared durable storage, then spends engineering effort to win back locality.

The number of failure boundaries grows. A transaction can be quorum-durable but not yet ingested. A layer can exist remotely but not yet be referenced by the authoritative index. Two pageservers can temporarily believe they are attached, so object names and deletion validation need generations. A broker can be unavailable without losing state, but WAL discovery may pause. A storage controller can restart and must reconstruct relationships from durable objects and observed nodes. “Where is the data?” has a different answer at each LSN milestone.

PostgreSQL compatibility also has an ongoing cost. An extension alone cannot override every assumption in the buffer manager, storage manager, startup, SLRU handling, replication state, and checkpoint ordering. Every supported PostgreSQL major version has a maintained Neon source-code fork. Upstream changes must be merged, patches re-evaluated, and storage-protocol compatibility tested. The repository contains vendor submodules for PostgreSQL 14 through 17 at this snapshot.

Finally, a self-hosted Neon cluster is not operationally equivalent to installing one PostgreSQL package. The operator inherits a distributed storage system: quorum placement, object-store durability, controller database safety, certificates and tokens, per-component upgrades, WAL retention, compaction health, cache capacity, and cross-component monitoring. Chapter 20 treats that as a real systems problem rather than presenting `cargo neon start` as a production recipe.

## Neon is still PostgreSQL, but it is not only PostgreSQL

Neon does not distribute query planning or one transaction across multiple compute nodes. A compute remains a PostgreSQL server with PostgreSQL concurrency control, catalog, executor, and SQL semantics. Sharding described later is storage sharding: a compute routes page requests and WAL-derived keys across pageserver shards. It is not a distributed SQL execution layer, and a branch still has a single primary writer at a time.

This distinction explains the architecture's shape. Neon keeps the hardest and most valuable compatibility surface—the PostgreSQL database engine—and replaces the durable page-storage lifecycle around it. The result is not “PostgreSQL rewritten in Rust.” Rust services surround a patched PostgreSQL compute with specialized WAL durability, temporal page storage, routing, and control.

At the end of the journey, Harbor Bank's elasticity and availability requirements become consequences of one invariant. If the system preserves an authoritative WAL history and can reconstruct every retained `page(key, LSN)`, it can replace a failed compute, create a branch by naming an ancestor LSN, move storage work between pageservers, and keep cold durable data in object storage. The rest of the book explains how the code makes that invariant true when processes crash and messages arrive late.

## Source trail

Begin with the repository [architecture overview](../README.md#architecture-overview), then read the motivation and alternatives in [`docs/rfcs/002-storage.md`](../docs/rfcs/002-storage.md), [`docs/rfcs/004-durability.md`](../docs/rfcs/004-durability.md), and [`docs/rfcs/014-storage-lsm.md`](../docs/rfcs/014-storage-lsm.md). The current component boundaries are visible in the workspace members in [`Cargo.toml`](../Cargo.toml) and the source-tree guide in [`docs/sourcetree.md`](../docs/sourcetree.md). For historical design context, Neon's [architecture decisions](https://neon.com/blog/architecture-decisions-in-neon) article explains why WAL durability and page serving became separate services.

Continue to [Chapter 2: The PostgreSQL Internals Neon Needs](02-postgres-primer.md).
