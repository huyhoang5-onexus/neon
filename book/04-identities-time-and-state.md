# 4. Identities, Time, and State

Distributed systems become confusing when one noun hides three identities or one progress number answers four questions. Neon has both problems. “The database” can mean a tenant, a branch timeline, a PostgreSQL database inside that branch, or an endpoint running compute. “The latest LSN” can mean WAL accepted on one safekeeper, committed by a quorum, decoded by a pageserver, flushed locally, or published remotely.

Before opening the component internals, we will build a vocabulary strict enough to reason about failures. The rule is simple: every identity needs a scope, and every LSN needs a claim.

## Tenant, project, and PostgreSQL database

A Neon **tenant** is the top-level storage isolation and ownership identity in this repository. `TenantId` is a 16-byte identifier rendered as hexadecimal. One tenant contains multiple Neon timelines and, on each timeline, a whole PostgreSQL cluster with its catalogs and potentially several PostgreSQL databases. It is therefore incorrect to equate a tenant with one SQL database created by `CREATE DATABASE`.

The hosted product has used user-facing terms such as *project* around a similar ownership boundary. Product terminology can evolve; source code consistently scopes storage operations with `TenantId` or `TenantShardId`. This book uses *tenant* when discussing the repository.

Multitenancy changes the security model. A pageserver process handles many tenant shards, and a safekeeper process holds many tenant-timeline WAL streams. Every administrative call, storage object path, log span, metric, and redo process must maintain that scope. A PostgreSQL superuser is powerful inside one compute, so tenant-provided WAL is not automatically safe to replay in the pageserver process; Chapter 16 explains the per-tenant redo sandbox.

## Timeline and branch

A Neon **timeline** is the durable storage identity for one branch of a tenant. `TimelineId` is another 16-byte identifier. A user-visible branch name such as `main` or `risk-model-test` is control-plane metadata that resolves to a timeline ID; the pageserver's long-term identity is the ID, not the mutable display name.

A child timeline records an optional `ancestor_timeline_id` and an `ancestor_lsn`. That pair says, “for history not supplied by this child, inherit the ancestor through this exact point.” The child may then ingest its own divergent WAL. A branch is cheap to create because the operation initially persists ancestry metadata rather than copying every layer.

This is unrelated to PostgreSQL's **WAL timeline ID**, a numeric recovery-history identifier created around promotion. When source or logs mention a `TimelineId` beside a `TenantId`, they normally mean Neon. When tools discuss a PostgreSQL timeline history file or the leading portion of a WAL segment name, they mean PostgreSQL.

## Endpoint and compute

An **endpoint** is the service identity users connect to. It binds connection policy and compute lifecycle to a tenant timeline. The endpoint can be suspended while its timeline remains durable, and it can later resolve to a newly provisioned process on another host.

A **compute** is a running patched PostgreSQL instance, supervised by `compute_ctl`, serving an endpoint or another role. The same timeline can be read by a primary compute, physical read replicas, or a static historical compute, subject to one-primary and retention rules. Compute-local identity matters for logs and cancellation, but it is not the durable database identity.

The distinction explains scale-to-zero. Suspending an endpoint terminates a compute; it does not delete the endpoint, tenant, or timeline. Restarting it gives the endpoint a new compute incarnation and new disposable caches while retaining the same storage identity.

## Tenant shard and stripe

A **tenant shard** combines `TenantId` with a `ShardIndex`. An unsharded legacy tenant is represented differently from a modern one-shard tenant, but both cover the whole logical storage keyspace. A multi-shard tenant distributes relation blocks in wide stripes. `ShardIdentity` contains the shard number, shard count, stripe size, and mapping-layout version needed to decide whether a key belongs locally.

Ordinary relation blocks are distributed. Some metadata must be present on all shards; some special structures live on shard zero so it can produce a basebackup without cross-shard coordination. The mapping preserves contiguous runs of block locality while hashing relation and stripe information to spread large or numerous relations. The mapping can change when shard count changes, so shard splitting is a controlled data-migration operation rather than a local modulus tweak.

A timeline exists conceptually across all shards of its tenant. Each pageserver shard owns only its relevant keys plus replicated metadata, and page-service clients route block requests accordingly. Storage-controller APIs hide this fan-out for many management operations.

## Node, location, and attachment

A pageserver or safekeeper process has a **node ID** registered with the storage controller. A **location** is the pairing of a tenant shard and a pageserver node. Location configuration tells a pageserver whether and how to maintain that shard.

An **attached** location actively serves and ingests the tenant shard. A **secondary** location maintains a warm local cache of remote layers without being the active writer. More detailed modes support migration: variants historically named `AttachedSingle`, `AttachedMulti`, and `AttachedStale` control whether a location may upload or delete while old and new nodes overlap. Source models continue to evolve, so Chapter 14 grounds the current state machine in `LocationConfig` and the reconciler rather than relying on names alone.

The storage controller stores desired placement as **intent** and compares it with observed node state. A **reconciler** drives API calls until observed configuration matches intent. This is not distributed query coordination; it is convergent fleet control.

## Three kinds of term or generation

Neon has three monotonically changing numbers with different authorities. Treating them as one generic epoch is a common and dangerous mistake.

To **fence** a stale participant is to change the authority token checked at a protected operation so the old participant's work is rejected. It is like changing an electronic door lock: the old keycard and its holder may still exist, but the guarded door no longer accepts it. Fencing does not kill a partitioned process, and it protects only boundaries that actually validate the term or generation. This is why an obsolete pageserver may still upload a harmless generation-qualified orphan while being unable to replace the active catalog or authorize deletion.

A safekeeper **term** belongs to the proposer–acceptor consensus history for one tenant timeline. A new compute proposer requests a higher term, and safekeepers persist their vote. The term fences an old proposer and, together with term history, identifies which WAL prefix can be recovered. The term is about *who may extend the WAL history*.

A safekeeper **membership generation** identifies the voter configuration. Dynamic replacement can pass through a joint configuration so old and new sets overlap safely. It is about *which safekeepers constitute the quorum*.

A pageserver **attachment generation** is issued by the storage controller for a tenant-shard attachment. Remote layer and index objects carry it, and deletions are validated against the generation authority. It is about *which pageserver incarnation may publish and retire remote storage state*.

The scopes are different enough to memorize:

| Number | Authority | Fences |
| --- | --- | --- |
| WAL term | safekeeper consensus | stale compute proposers |
| membership generation | safekeeper reconfiguration protocol | stale voter configurations |
| attachment generation | storage controller's durable state | stale pageserver remote writers/deleters |

An endpoint restart can trigger a new WAL term without moving the pageserver. A pageserver migration can issue a new attachment generation without promoting PostgreSQL. Replacing a safekeeper can change membership while the compute and pageserver locations stay fixed.

## LSNs are positions, not clocks

PostgreSQL displays an LSN as `HIGH/LOW`, two hexadecimal halves of a 64-bit byte offset. `0/32A91F0` means the byte position `0x032A91F0`; adding `0x100` means 256 bytes of WAL later. The low half wraps into the high half as ordinary 64-bit arithmetic. The `Lsn` type in [`libs/utils/src/lsn.rs`](../libs/utils/src/lsn.rs) parses, formats, aligns, and compares this value.

An LSN has no universal wall-clock meaning. WAL volume depends on workload. A quiet hour can advance less than a busy second. PostgreSQL commit-timestamp records and pageserver metadata can help map a timestamp to an approximate or exact retained LSN for PITR, but subtracting “seven days” from an LSN is meaningless. Neon retention combines a byte-oriented GC horizon with a time-oriented PITR interval only after mapping each policy into a cutoff LSN.

Record boundaries matter. A request should normally name the end of a complete WAL record, and layer LSN ranges conventionally use an inclusive start and exclusive end. Pageserver code often adds one when querying a coverage structure whose end is exclusive. Aligning a branch point is not cosmetic: publishing half a record could expose only part of one atomic storage modification.

## Compute-side LSNs

The compute's local PostgreSQL machinery exposes familiar positions such as WAL insert, write, flush, receive, and replay LSN. Neon adds semantics where pages leave the machine.

For a primary page miss, the page request can represent “latest” while carrying `not_modified_since`, the last-written LSN known for that page. Before trusting the hint, compute ensures required WAL has been flushed. For a replica, `request_lsn` is normally the replay position, because the replica must see a database state no newer than its applied WAL.

The page request's two positions answer different questions:

```text
request_lsn          Which database history point may this compute observe?
not_modified_since   Through which point must the pageserver ingest to know this page is unchanged?
```

If the pageserver is behind both, it waits. If it has ingested through the last modification, it may return that page without waiting for unrelated later WAL through the nominal request position. The request is invalid when `request_lsn < not_modified_since`. A fabricated too-old hint can produce undefined behavior, so the compute's last-written-LSN cache participates in correctness.

A static compute holds an explicit historical LSN. An **LSN lease** asks storage retention not to collect that point before a deadline. Physical replicas report a standby horizon so history they may request is retained. These are time-limited promises, not permanent pins.

## Safekeeper-side LSNs

Each safekeeper has a **flush LSN**: WAL through that position is durable on that node. It can be ahead of the cluster commit point because one node may have received an uncommitted tail from a failed proposer.

The **commit LSN** is the prefix known committed by the proposer according to a quorum and propagated to safekeepers. Normal downstream WAL senders must not expose an arbitrary uncommitted tail as database truth. A special recovery stream can read farther under term checks so a newly elected proposer can reconcile history.

Safekeepers also track positions used for retention. `backup_lsn` says how far raw WAL backup has progressed. `remote_consistent_lsn` reflects pageserver-published remote durability reported downstream. `peer_horizon_lsn` and local start positions protect peer recovery and available WAL ranges. The removal horizon is a conservative minimum of applicable obligations; no single high watermark is permission to delete past a lower one.

Older design documents use names such as `RestartLSN`, epoch, and Volume Complete LSN (`VCL`). They are useful for understanding the consensus lineage, but current code expresses recovery in terms, term histories, membership, flush positions, and common history. This book introduces an old term only where a source file or historical RFC requires it.

## Pageserver-side LSNs

A pageserver WAL connection may distinguish `last_received_lsn` from record processing. Bytes or interpreted batches can arrive before a complete modification is published.

The timeline's **last record LSN** is the end of the last complete WAL record ingested and made visible to readers. `Timeline::finish_write` advances it only after all key changes in the modification are installed. A page-service call requesting something newer waits through `Timeline::wait_lsn`.

The **disk-consistent LSN** is the local crash-recovery boundary. All history through it is represented by durable local layer files and metadata sufficient to restart ingestion from there. WAL can be visible beyond it in an open or frozen ephemeral layer. After a pageserver crash, that newer interval may need to be streamed again.

The remote client distinguishes **projected** and **visible remote-consistent LSN**. Projected progress can reflect completion in the local upload queue's current generation. Visibility adds the generation-validation and deletion-queue constraints needed before other components may rely on it. A stale attachment must not advance the safekeeper's deletion horizon based on remote state that will not be authoritative after failover.

Other positions shape history. `initdb_lsn` is the first valid bootstrapped point. `ancestor_lsn` clamps inherited reads. An **applied GC cutoff** says how far deletion has actually advanced, while planned PITR and space cutoffs say how far policy would like it to advance. Branch points, leases, and standby horizons can hold the effective cutoff back. `image_consistent_lsn` describes how far image coverage makes keys reconstructible without older deltas for relevant operations.

## There is no single “latest” ordering table

For one healthy flow on one timeline, the conceptual dependency looks like this:

```text
safekeeper quorum commit
          ↓
pageserver complete-record ingest
          ↓
pageserver local durable layer boundary
          ↓
validated remote published boundary
```

It is reasonable to expect the downstream receipts not to justify a position absent upstream history. It is not safe to build monitoring that blindly asserts every sampled numeric value has that order. Metrics can come from different nodes and moments. A pageserver can reconnect to a more advanced safekeeper. Remote projected and visible values differ. Sharded ingest can advance shards differently. A safekeeper's local flush may exceed quorum commit. A pageserver's last received position may exceed its last complete record.

Instead, state an invariant with its viewpoint: “this pageserver timeline cannot serve beyond its `last_record_lsn`”; “this safekeeper must not remove WAL needed below its conservative horizon”; “this compute commit waiter is released at the proposer-calculated quorum position.” Chapter 18 turns those claims into an LSN telescope for operators.

## Lifecycle states matter as much as positions

A large LSN does not mean an object is ready. A pageserver timeline can be loading, active, stopping, broken, archived, or represented as an offloaded stub depending on the operation. `wait_lsn` first requires a state in which ingestion can progress. A tenant shard can be attaching while remote indices load, active while background loops run, or stopping while gates drain in-flight tasks.

The safekeeper timeline can be absent, creating, loaded, offloaded, deleting, or invalid after a failed load. Its WAL store may need restoration before it can serve a stream. A compute moves through empty, initializing, running, configuration, and termination states under `compute_ctl`. The proxy distinguishes wakeable absence from a permanent authentication or configuration failure.

These state machines prevent a subtle fallacy: “the data exists somewhere, so the request should succeed now.” Availability requires the right identity, authority, lifecycle state, and progress position at once.

## A worked identity card

For `transfer-742`, imagine the following values just before the `az-a` failure:

```text
TenantId:        aaaa...01
TimelineId:      bbbb...10      branch name: main
TenantShardId:   aaaa...01-0104 shard 1 of 4
Endpoint:        ledger-primary
WAL term:        42
Membership gen:  7
Attachment gen:  105
Commit LSN:      0/32A91F0
Last record LSN: 0/32A91F0
Disk consistent: 0/3290000
Remote visible:  0/3280000
```

The commit is safe even though the pageserver's local and remote durable boundaries lag. A page miss for either modified account can be served once complete-record ingest reaches `0/32A91F0`; it does not have to wait for a local layer flush. When `az-a` removes the attached pageserver, generation 105's authoritative remote view reaches only `0/3280000`, so the replacement attachment in `az-b` or `az-c` must obtain later WAL from the two surviving safekeepers. Those safekeepers cannot trim solely because one stale process projected farther. A newer WAL term and attachment generation fence processes stranded behind the zone partition. If `risk-model-test` branches at `0/3200000`, its child reads never inherit `main` beyond that point, no matter how far `main` later advances.

That paragraph is the Neon consistency model in miniature.

## Source trail

Identity primitives are in [`libs/utils/src/id.rs`](../libs/utils/src/id.rs), LSN parsing and arithmetic in [`libs/utils/src/lsn.rs`](../libs/utils/src/lsn.rs), and shard identity/mapping in [`libs/pageserver_api/src/shard.rs`](../libs/pageserver_api/src/shard.rs). The pageserver timeline fields have unusually valuable comments in [`pageserver/src/tenant/timeline.rs`](../pageserver/src/tenant/timeline.rs), with persisted metadata in [`pageserver/src/tenant/metadata.rs`](../pageserver/src/tenant/metadata.rs). Safekeeper consensus and progress structures live in [`safekeeper/src/safekeeper.rs`](../safekeeper/src/safekeeper.rs) and [`safekeeper/src/state.rs`](../safekeeper/src/state.rs). Storage placement terminology begins in [`docs/storage_controller.md`](../docs/storage_controller.md). The focused Rust LSN tests are in [`libs/utils/src/lsn.rs`](../libs/utils/src/lsn.rs), and this book preparation executed `lsn::tests::test_lsn_strings` successfully.

Continue to [Chapter 5: The Stateless Compute](05-the-stateless-compute.md).
