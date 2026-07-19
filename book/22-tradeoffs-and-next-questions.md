# 22. Trade-offs and the Questions That Remain

Harbor Bank's business day continues. `ledger-primary` grew to meet the traffic peak, the acknowledged `transfer-742` survived the 11:07 loss of `az-a`, reconnecting clients reached a replacement compute, and the idle `risk-model-test` compute later stopped without copying or deleting production history. From the application's point of view, PostgreSQL behaved normally. From the operator's point of view, “normal” was produced by cross-zone safekeeper placement, pageserver recovery, immutable layers, a regional object-store index, generations, a storage controller, an external compute scheduler, a proxy, and caches at several levels.

Architecture is the art of choosing where complexity earns its keep. This final chapter revisits Neon's choices without treating the resulting system as either magic or gratuitous machinery.

## Keep PostgreSQL, accept a source-code fork

Neon's most consequential product decision is also a technical constraint: execute real PostgreSQL rather than emulate its SQL surface. The compute retains PostgreSQL's optimizer, executor, MVCC, lock manager, wire protocol, catalog, extensions, and operational behavior. Application compatibility is therefore much deeper than syntax compatibility.

The price is a maintained PostgreSQL source-code fork. An extension can install hooks only where core exposes them. Neon needs storage-manager selection, prefetch integration, page last-written-LSN tracking, startup at a supplied consistent point, WAL logging for otherwise-local state, SLRU on-demand behavior, checkpoint/walproposer ordering, and version-specific redo support. Some changes can move upstream or become narrower over time, but supported PostgreSQL majors still require rebasing, building, and compatibility testing.

This trade is sensible when PostgreSQL compatibility is the product's center of gravity. It would be questionable for a new engine whose main goal was multi-writer distributed transactions or a radically different execution model. Neon storage sharding does not turn one SQL transaction into distributed query execution; a primary compute remains the PostgreSQL concurrency authority for its branch.

The next question for contributors is not “can the source-code fork disappear?” in the abstract. It is more useful to ask, patch by patch: can upstream provide a safe hook, can a behavior be expressed in an extension, and what invariant would be lost? [`docs/core_changes.md`](../docs/core_changes.md) is organized around exactly that discipline.

## Make WAL the write interface, inherit its sharp edges

Sending WAL instead of dirty pages preserves PostgreSQL's existing commit and recovery semantics. The sequential stream is efficient to replicate, and a quorum can acknowledge a compact append without waiting for random page organization or object-store publication. The pageserver can derive multiple page changes from one record and materialize images when useful.

This choice also means WAL must contain everything needed after local compute state disappears. Upstream optimizations that rely on recoverable local pages, cached sequence ranges, unlogged index-build phases, or auxiliary files need re-examination. Neon adds WAL where necessary and treats a dirty permanent page without sufficient logging as a correctness failure.

WAL is not a ready-made random-read format. The pageserver pays the transformation cost: decode by PostgreSQL major version, map records to keys, duplicate multi-block records where appropriate, maintain metadata, build layers, and redo page-specific record sequences. A long chain of deltas makes reads slow; materializing every page version makes writes and storage expensive. Compaction and image policy sit between those extremes.

The separation between quorum commit and pageserver readiness is a deliberate latency trade. It keeps the object store off the foreground commit path, but a cold read of a just-written page can wait for ingestion. Backpressure is the bill collector. If pageserver or remote progress falls far enough behind, the system must slow writers before safekeeper disks become an unbounded second archive.

## Separate WAL durability from page serving

Safekeepers are optimized for replicated append and consensus. Pageservers are optimized for multi-tenant random reads, WAL interpretation, compaction, caching, and remote-object publication. Keeping them separate makes each failure model and resource profile easier to reason about. A pageserver can be rebuilt from remote state plus retained WAL without participating in every commit. A safekeeper quorum does not need to understand page keyspaces or run compaction.

The cost is another asynchronous boundary. Operators must track quorum health, pageserver ingest lag, local flush lag, remote publication lag, raw WAL backup, and removal horizons. Safekeepers need enough capacity to bridge downstream outages. Pageservers need discovery and feedback channels. Recovery must decide which component's receipt is authoritative for each interval.

Combining the services would not remove these jobs; it would put consensus, WAL append, page indexing, cache eviction, and object upload into one failure domain. The current split reflects the principle that the smallest correctness-critical synchronous service should do as little as possible. Whether future deployments converge some processes for cost or operational simplicity is an implementation question; the logical boundaries would still be worth preserving.

## Use object storage as cataloged truth, not a filesystem

Object storage offers durability, elasticity, and favorable cold-data economics. It does not offer a general multi-object transaction, a fencing primitive for stale clients, or the small random writes of a local database filesystem. Neon adapts by writing immutable layer objects and publishing an authoritative `IndexPart` only after its referenced objects exist.

This design turns crash consistency into ordering. A crash before the index update can leak an unreachable object, which is a cost problem. An index that references a missing layer would be a correctness problem, so upload dependencies prevent it. Replaced objects are deleted only after an index stops naming them and the attachment generation is validated.

The system consistently prefers a leak over unsafe deletion. That is not sloppiness; it is the safe side of an impossibility imposed by stale writers and an object API without fencing. The storage scrubber exists because safe leaks still cost money. Operators need both truths: orphan objects do not redefine database state, and an unchecked orphan rate is an operational defect.

Local pageserver disk becomes a performance tier rather than the only canonical copy. This makes relocation and recovery possible, but cache sizing, eviction, heatmaps, and on-demand download enter read latency. A production design must ensure remote durability and lifecycle policy independently of whether current hot layers happen to be resident.

## Choose an LSM-like history, pay amplification deliberately

Immutable delta and image layers map naturally to the two-dimensional key-by-LSN problem. Appending recent changes is cheap. Object uploads are immutable. Branches can share ancestor layers. A layer map can search historical coverage, and compaction can rewrite physical layout without changing logical versions.

As with other LSM-family designs, the benefits come with read, write, and space amplification. Many overlapping L0 deltas increase read work. Compaction reads and rewrites live entries, consuming I/O. PITR and branches keep old versions. Image layers improve reconstruction but materialize keys that may not be read. Bottom-most GC compaction may rewrite a partly live layer just to remove obsolete history trapped inside it.

There is no universally correct compaction knob. A write-heavy tenant with a hot narrow key range, a huge append-only relation, and a branch-heavy development project produce different shapes. The repository contains a legacy default algorithm and a tiered compaction framework; it also contains circuit breakers and backpressure because maintenance can fail or fall behind. A useful future question is how much policy can be automatic without letting one tenant's amplification destabilize neighbors.

## Make branches cheap now, account for retention later

A Neon branch is initially ancestry metadata, so creation is fast and storage-light. Reads inherit the parent through the branch LSN; writes create child history. PITR is the same primitive with a historical branch point.

“Instant branch” does not mean “free forever.” An ancestor must retain the page history needed to reconstruct the child. A long-lived child at an old LSN can pin old layers. An aggressive PITR interval increases space. Detaching an ancestor requires materializing inherited state before severing the link. Deleting a parent safely requires accounting for descendants. Synthetic size exists partly to attribute this shared history economically.

Branches also do not provide a database merge algorithm. Divergent physical WAL histories cannot be reconciled by joining layer graphs. Application-level data migration, logical replication, dumps, or domain-specific merge tooling is still needed to bring changes back. The storage primitive makes cheap isolated histories; it does not solve semantic conflict resolution.

The operational question is therefore not just how many branches exist, but which historical points they retain and for how long. Retention policy is a capacity and compaction input, not merely a product setting.

## Call compute stateless, then specify the authority

“Stateless compute” communicates the right lifecycle property: losing a compute does not lose authoritative permanent relation history. It can also mislead readers into imagining an empty process with no local database state.

A compute has `PGDATA` scaffolding, shared buffers, a Local File Cache, local WAL used by PostgreSQL and walsenders, temporary and unlogged data, locks, backend state, and auxiliary material restored by a slim basebackup. The LFC may be prewarmed or have working-set information offloaded. These things materially affect latency and behavior while the process runs. They are disposable or reconstructible under the documented semantics, not nonexistent.

Disaggregation moves a buffer miss from nanoseconds or local microseconds toward network and sometimes object-store latency. Neon buys locality back with caching, prefetch rings, vectored page requests, pipelining, concurrent I/O, page-service throttling, warm secondary layers, and compute prewarm. Cold-start claims should always be paired with workload questions: how much bootstrap state is required, which working set is warm, and what happens on the first sparse random scan?

The correct test of statelessness is an authority test: after abrupt compute loss, can another compute reconstruct all acknowledged permanent state from safekeepers and pageservers without trusting the old local disk? It is not a claim that local state has zero value.

## Shard storage without pretending SQL is distributed

Wide-striped key sharding lets one tenant's relation blocks, ingest, compaction, and cache footprint span pageservers. It preserves locality inside a stripe and statistically distributes many stripes. Global metadata and shard-zero exceptions let bootstrap and metadata operations work without making every request a distributed transaction.

Changing shard count moves keys because the mapping is not a stable consistent-hash ring. Shard splitting therefore creates a new layout, copies or filters appropriate history, coordinates WAL ingest, updates routes, and eventually removes obsolete data. During transitions, clients and servers need enough layout context to route correctly.

The compute still plans and executes one PostgreSQL query. A sequential scan can fan page requests across storage shards, but joins and transaction locks are not distributed across SQL engines. Very large or adversarial access patterns can still create hotspots, and global/shard-zero state can concentrate special work. Storage sharding raises the capacity ceiling; it does not erase every single-primary limit in PostgreSQL.

## Centralize intent, harden the authority

The storage controller simplifies clients by presenting tenant-level operations over many shard locations. Its in-memory scheduler and reconcilers can react efficiently, while a durable PostgreSQL database stores nodes, tenants, generations, and other safety-critical objects. Relationships that can be reconstructed from intent and observed state need not all be synchronously persisted.

This is an availability and correctness trade. Central intent prevents every pageserver from running its own placement consensus. Generation issuance gives remote writers a common fence. The controller database then becomes safety-critical infrastructure: placing it on ephemeral disk would undermine attachment generation guarantees. Controller leadership and restart behavior must prevent two instances from producing conflicting side effects.

The hosted compute control plane is another authority and is outside the repository's complete implementation. Source readers should resist filling the gap with assumptions. The proxy shows the API contract to wake and locate compute; `compute_ctl` shows how a provisioned node configures PostgreSQL; the activity monitor reports liveness inputs. The exact fleet scheduler, autosuspend decision, product metadata, and managed deployment automation are not proven by this source tree.

## Availability is bounded, durability is layered

Neon's design aims to preserve acknowledged data across the expected loss of a compute, a minority of safekeepers, or a pageserver's local disk. It cannot make all dependencies disappear. Losing a safekeeper majority stops durable writes. A sufficiently long object-store outage fills finite WAL capacity. A cold replacement pageserver may be slower while downloading layers and replaying WAL. A broken control plane can delay waking or routing even while data remains safe.

This is a healthy distinction. Durability asks whether acknowledged bytes can be recovered. Availability asks whether a valid request completes now. Performance asks how long it takes. A system can be durable but unavailable, available for stale administrative reads but unable to commit, or correct but temporarily slow during cache warming. Chapter 17's matrix should be the default language during incidents.

Harbor Bank's required HA topology makes that distinction concrete. One safekeeper in each of `az-a`, `az-b`, and `az-c` lets two survivors retain quorum after one zone fails. The attached pageserver and warm secondary locations occupy different zones, durable layers live in a regional object store, and the survivors retain enough capacity to attach storage and start a replacement `ledger-primary`. The controller or operator must reconcile placement, the external scheduler must provision compute, and the proxy must reroute reconnecting clients. Process count without fault-domain placement, automation, and capacity is not availability.

Under those assumptions, the target RPO for an acknowledged transfer is zero: the quorum-approved WAL prefix survives. RTO remains nonzero because failure detection, pageserver catch-up, compute startup, cache warming, and routing take time. Existing sessions and in-flight responses are not failed over. A caller that did not receive the result of `transfer-742` must use Harbor Bank's durable idempotency record to discover the outcome rather than repeat a debit. Neon enables recovery of PostgreSQL state; it neither defines balanced-ledger rules nor absolves the application from transaction design, authorization, audit, and reconciliation.

## How to evaluate changes to Neon

When reading a new RFC or pull request, ask which receipt changes. Does it alter when compute acknowledges commit, when a pageserver exposes a record, when local state becomes crash-consistent, or when remote progress becomes visible? Then ask who has authority to advance that receipt and who may delete the previous representation.

For read-path changes, identify the requested `(key, LSN)`, the retention guard, the base image, the delta sequence, and the behavior if a layer is remote. For write-path changes, identify the WAL completeness rule, quorum term, page-ingest publication boundary, and backpressure ceiling. For control changes, identify the durable intent, generation or term fence, idempotency key, and reconciliation behavior after a crash.

Finally, classify the evidence. Executable current code and integration tests show implemented behavior. A TLA+ model explores a deliberately simplified consensus state space. An RFC explains a desired design. A hosted-product document describes a service that may include private orchestration. None is a substitute for the others.

## Open paths visible in this snapshot

The repository contains several transitions worth watching. The page service supports legacy libpq pagestream protocols and a gRPC service path. Compute has a newer communicator-process direction alongside the backend-local communicator that serves ordinary reads today. Pageserver compaction has legacy and tiered frameworks. Direct I/O and concurrent read-path work continue to reshape caching. Compute prewarm and endpoint storage make replacement less cold without becoming authoritative durability. Safekeeper membership reconfiguration and peer recovery broaden the original static-quorum model.

These are not loose ends that invalidate the architecture. They reveal where the system is investing: reducing read latency and per-backend overhead, controlling amplification, shortening migration and restart gaps, and making fleet operations safer. The core contract remains recognizable: commit an ordered WAL history, transform it into reconstructible page versions, publish immutable authoritative state, and route replaceable computes to it.

## The compact mental model

If only one paragraph survives the book, let it be this one:

> A Neon primary is PostgreSQL whose durable write interface is a consensus-protected WAL stream and whose permanent-page read interface is `page(key, LSN)`. Safekeepers make the recent WAL history durable and fence writers. Pageservers transform committed WAL into a temporal key-value store of PostgreSQL pages, publish immutable layers through an authoritative remote index, and reconstruct requested versions. Branches name ancestry points in that history. Controllers place and fence storage work; proxies and an external control plane manage replaceable compute access. Every background task exists to keep one of those receipts timely without weakening it.

That model is small enough to carry into the source and precise enough to debug with.

## Source trail

Revisit the design motivations in [`docs/rfcs/002-storage.md`](../docs/rfcs/002-storage.md), durability split in [`docs/rfcs/004-durability.md`](../docs/rfcs/004-durability.md), LSM choices in [`docs/rfcs/014-storage-lsm.md`](../docs/rfcs/014-storage-lsm.md), remote fencing in [`docs/rfcs/025-generation-numbers.md`](../docs/rfcs/025-generation-numbers.md), and storage sharding in [`docs/rfcs/031-sharding-static.md`](../docs/rfcs/031-sharding-static.md). [`docs/rfcs/README.md`](../docs/rfcs/README.md) explains what an RFC does and does not mean. Current defaults and feature paths must be checked in code rather than inferred from RFC age.

Use the [glossary](90-glossary.md) while reading source, and the [references](91-references.md) when a summarized database or distributed-systems concept deserves a deeper treatment.
