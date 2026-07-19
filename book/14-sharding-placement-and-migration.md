# 14. Sharding, Placement, and Migration

Harbor Bank's growth is successful in the least convenient possible way. Its transfers relation is becoming enormous, write rate climbs during business hours, and nightly reconciliation performs wide reads just as background maintenance is catching up. The pageserver that owns the tenant approaches the limits of both its local SSD and its compaction budget. Object storage has room, but that does not solve the immediate problem. The pageserver still needs local working space, network bandwidth, CPU time for WAL ingestion, and I/O capacity for balance reads, statements, fraud analysis, and compaction. Moving the whole tenant to a larger machine merely postpones the next incident.

Neon responds by dividing a tenant's storage across pageservers. The important word is *storage*: PostgreSQL still presents one database and one transaction stream. Sharding is below SQL, relations, and query planning. A compute node sends page requests to the appropriate pageserver shards, while each pageserver stores only its part of the versioned key space.

That design creates a second problem. Once a tenant is no longer synonymous with one directory on one machine, somebody must remember where every shard should live, move it safely when machines fail or require maintenance, and reconfigure computes without exposing those details to callers. The storage controller exists to solve that placement problem.

## Splitting the key--LSN plane

The pageserver can be viewed as a versioned key-value store. A key identifies a PostgreSQL object such as a relation block or a piece of metadata, and the LSN dimension identifies versions of that key through time. This gives us a two-dimensional plane: keys on one axis and LSNs on the other.

Neon shards along the key axis, not the LSN axis. Dividing by key distributes current ingestion, read traffic, compaction work, and resident data. Dividing by history would help historical reads but would leave all current writes converging on one owner. The static-sharding design therefore gives exactly one shard responsibility for an ordinary relation page at a given shard layout, while allowing every shard to advance through the same WAL history.

The concrete key is defined in [`libs/pageserver_api/src/key.rs`](../libs/pageserver_api/src/key.rs). For a relation block it contains the tablespace OID, database OID, relation number, fork number, and block number. Other prefixes represent relation sizes, directory state, auxiliary files, SLRUs, and similar metadata. The storage layer generally treats the key as opaque; PostgreSQL-aware mapping code gives the fields their meaning.

A naive range partition would keep a large relation together and recreate the original hotspot. Hashing every page independently would spread load well but destroy useful locality: a sequential scan would spray tiny requests across every shard. Neon uses *wide striping* as the compromise. Contiguous runs of blocks form stripes, and a hash of the relation number and stripe number selects a shard. The current default stripe is 2,048 PostgreSQL pages, or 16 MiB at the standard 8 KiB page size. Nearby pages usually travel together, while a sufficiently large relation is spread over the tenant's shards. The implementation lives in [`libs/pageserver_api/src/shard.rs`](../libs/pageserver_api/src/shard.rs), and matching logic must exist on the compute side. A disagreement here is a data-corruption bug, not a load-balancing imperfection.

Not every key follows this rule. Some metadata must be visible on every shard. Other data is deliberately held on shard zero. SLRU data and unlogged-table initialization forks, for example, must be available where a base backup can be assembled without a distributed transaction among pageservers. This is why “one key has one owner” is a useful first model but not the complete protocol. The methods `is_key_local`, `is_key_global`, and the shard-zero rules in the source are the precise contract.

The identifiers encode this distinction carefully. `TenantShardId` combines a tenant ID with a shard number and shard count. A legacy unsharded tenant has the special suffix `0000`; a modern one-shard tenant has shard zero of count one. For a four-shard tenant, the suffixes are `0004`, `0104`, `0204`, and `0304`. Keeping “unsharded” distinct from “one shard” permits old remote-storage paths to remain readable.

## Why a split is an operation, not a setting

Changing the shard count changes the result of the key-to-shard function. It cannot be performed by editing a configuration value while writes continue. Existing layers were produced under the old identity, computes may still route requests using the old layout, and remote object storage contains authoritative indexes for the old shards.

A shard split is consequently a coordinated state transition. The controller asks pageservers to create child shards, the storage system makes data available under the new identities, and the control path eventually tells computes to use the new shard set and stripe size. Old shards cannot be discarded until the new remote state is durable and the cutover has committed. Retry and restart behavior matters at every boundary, because a controller or pageserver can disappear midway through the operation.

The detailed state machine has evolved since the original proposal in [`docs/rfcs/032-shard-splitting.md`](../docs/rfcs/032-shard-splitting.md). For current behavior, read the split state persisted by [`storage_controller/src/persistence/split_state.rs`](../storage_controller/src/persistence/split_state.rs), the pageserver API models in [`libs/pageserver_api/src/models.rs`](../libs/pageserver_api/src/models.rs), and the integration cases in [`test_runner/regress/test_sharding.py`](../test_runner/regress/test_sharding.py). The durable lesson is more important than any particular intermediate enum: a new mapping is not live merely because its files have been created. Storage durability, controller state, and compute routing must agree.

## The storage controller as an API boundary

Without a controller, every caller would need to know that tenant A has four shards on pageservers 7, 11, 19, and 23, and that one of those shards is currently migrating. Neon instead exposes a pageserver-compatible tenant and timeline API through the storage controller. One tenant-level request can fan out to the relevant shards. Separate `/control/v1`, `/debug/v1`, and `/upcall/v1` families cover cluster management, engineering operations, and callbacks from pageservers. The route definitions are in [`storage_controller/src/http.rs`](../storage_controller/src/http.rs).

This service must not be confused with the directory named [`control_plane`](../control_plane). That crate is `neon_local`, a development and test orchestrator. Neon's hosted cloud control plane is not implemented in this repository. The storage controller *is* a production-oriented storage service, but it expects an external deployment system and a compute-notification integration around it.

The controller is deliberately an in-memory reconciler backed by PostgreSQL. Durable objects such as nodes, tenants, shard identities, scheduling policies, and generation numbers are stored through [`storage_controller/src/persistence.rs`](../storage_controller/src/persistence.rs). Many relationships are reconstructed from pageservers during startup instead of being written on every transition. This reduces database traffic, but it means startup includes discovery and reconciliation rather than merely deserializing a perfect snapshot.

For an attached shard, the controller distinguishes *intent* from *observed state*. Intent says where the shard ought to be attached and where its secondary locations ought to be. Observed state records what the controller currently believes each pageserver is doing. Scheduling changes intent. Reconciliation performs remote API calls until observed state matches it. A periodic loop retries unfinished work, which turns many transient failures into delayed convergence instead of special recovery procedures.

The [`Scheduler`](../storage_controller/src/scheduler.rs) chooses nodes under placement constraints. A [`Reconciler`](../storage_controller/src/reconciler.rs) receives a snapshot of the work it must perform and reports its result back to the main [`Service`](../storage_controller/src/service.rs). It does not hold the service's central state lock while waiting on network I/O. This separation is central to the implementation: decisions about desired topology remain serialized and understandable, while slow operations run concurrently under explicit limits.

## Generations fence stale writers

Migration creates a dangerous interval in which two pageservers may both have local state for one shard. A crashed or partitioned old node may later return. Object stores do not offer a convenient lease that fences that node from all future writes.

Neon uses a monotonically increasing attachment generation issued through the controller's durable PostgreSQL database. Before attaching at a new primary location, the reconciler advances the generation transactionally. Remote layer objects and indexes carry generation information, and deletion work is validated before execution. A stale pageserver may waste work or temporarily hurt availability, but it must not delete data referenced by a newer attachment.

This is a recurring Neon pattern: use an existing strongly consistent database for small pieces of control metadata rather than embedding another consensus protocol in every storage process. The database is therefore not optional operational bookkeeping. Losing or rolling it back can break the fencing history that protects remote data.

## Warm secondaries and live migration

Attaching a tenant to an empty pageserver is safe but can be slow. The new node must download indexes and hot layers from object storage, then ingest recent WAL. A secondary location shortens that path by maintaining a local cache without acting as the authoritative attached writer. The attached node periodically publishes a heatmap describing useful layers; secondaries use it to keep likely working data resident.

For Harbor Bank, those locations are also part of the availability design. The example region has three independent availability zones: `az-a`, `az-b`, and `az-c`. One of three safekeepers runs in each zone. The attached pageserver location and its warm secondary locations are deliberately separated across zones, the durable layer catalog lives in a regional object store, and the surviving zones reserve enough compute, pageserver, network, and WAL-replay capacity to absorb a failure. Merely starting three processes on hosts that share `az-a` would increase process count without providing zone fault tolerance. Placement across failure domains is the HA feature.

At 11:07, suppose `az-a` disappears. The failure takes `ledger-primary`, one safekeeper, and the attached pageserver with it. The safekeepers in `az-b` and `az-c` still form a quorum, so every transfer already acknowledged by the old compute remains in the authoritative WAL prefix. Harbor Bank's configured recovery workflow or an operator directs the storage controller to advance the attachment generation and attach or promote a surviving pageserver location, which recovers from the regional object store plus retained WAL. An external compute scheduler—part of the production control plane, not this storage controller—must start a replacement `ledger-primary` in a surviving zone. The compute-routing integration publishes the surviving shard routes, and the proxy can then direct reconnecting applications to the new incarnation.

That sequence protects data but takes time. Client sessions attached to the failed VM disappear; transactions with no conclusive response may have an ambiguous outcome and must be resolved through Harbor Bank's idempotency keys and transfer ledger. Warm pageserver state and reserved survivor capacity reduce recovery time, but they do not turn failover into an instantaneous socket migration. Chapter 17 separates this zero-data-loss target for acknowledged transfers from the nonzero recovery time experienced by callers.

During a healthy live migration, the controller can prepare the destination while the source remains available. In simplified form, it makes the source stale for new remote mutations, advances the generation, attaches the destination in a multi-attachment-safe mode, warms and catches it up, notifies computes to use it, promotes the destination to the single attached location, and leaves the old source as a secondary or detaches it. The actual location modes and reconciliation ordering exist to make each retry idempotent and each interruption recoverable.

The compute notification is part of correctness for availability. The storage controller calls a configured hook with the tenant's pageserver shard locations and stripe size. The recipient updates `neon.pageserver_connstring` and `neon.shard_stripe_size`, reloads PostgreSQL, and acknowledges only after the new routing is active. In `neon_local`, the controller integrates directly with local endpoints. A self-hosted production deployment must supply an equivalent service; the repository does not provide Neon's hosted implementation.

When a source is dead, the controller skips the graceful source steps and attaches elsewhere from durable remote state plus WAL. That recovers correctness, but a cold destination has a larger availability and latency penalty. High availability is therefore not a Boolean property attached to the word “secondary.” It depends on fault-domain placement, secondary freshness, regional object-storage health, WAL availability, failure detection, sufficient survivor capacity, and successful compute reconfiguration.

The same machinery supports node maintenance. Draining changes scheduling policy so shards move away, bounded reconciliation prevents a thundering herd, and `PauseForRestart` tells an orchestrator that best-effort evacuation has completed. Filling returns a restarted node to service and lets placement optimization rebalance it. Large non-HA tenants may be deliberately skipped because moving them within a maintenance window would be worse than accepting a controlled interruption.

## Lab: watch the controller converge

**Validation status: not run in this workspace.** The checkout did not contain built Neon/PostgreSQL binaries or a synchronized Python environment. The following commands use repository tests that CI exercises, but they require the testing build described in Chapter 19.

Start with the bounded smoke tests rather than constructing a new orchestrator:

```bash
./scripts/pytest \
  test_runner/regress/test_sharding.py::test_sharding_smoke \
  -s --log-cli-level=INFO

./scripts/pytest \
  test_runner/regress/test_storage_controller.py::test_storage_controller_smoke \
  -s --log-cli-level=INFO
```

Read the two test bodies before running them. Record the tenant ID, each `TenantShardId`, the pageserver chosen for it, and the stripe size. For three relation block numbers separated by less than and more than 2,048 blocks, predict whether they remain in one stripe, then use the mapping function in [`libs/pageserver_api/src/shard.rs`](../libs/pageserver_api/src/shard.rs) to check the prediction. In the controller test, compare intended and observed placement before and after reconciliation. The useful observation is not that every request is instantaneous; it is that retries converge on one generation-fenced placement.

For a longer experiment, select `test_storage_controller_graceful_migration` with `-k`. It exercises warm-secondary cutover and is intentionally more expensive. Do not treat its test-time heartbeat values or concurrency settings as production recommendations.

## Source trail

The architectural overview is in [`docs/rfcs/2025-02-14-storage-controller.md`](../docs/rfcs/2025-02-14-storage-controller.md). The key-space rationale begins in [`docs/rfcs/031-sharding-static.md`](../docs/rfcs/031-sharding-static.md), while current mapping code is in [`libs/pageserver_api/src/shard.rs`](../libs/pageserver_api/src/shard.rs). Migration and maintenance are described in [`docs/rfcs/028-pageserver-migration.md`](../docs/rfcs/028-pageserver-migration.md) and [`docs/rfcs/033-storage-controller-drain-and-fill.md`](../docs/rfcs/033-storage-controller-drain-and-fill.md). Current behavior is best triangulated with [`storage_controller/src`](../storage_controller/src) and the sharding/controller integration tests.

Next: [15. Serverless Lifecycle and Proxy](15-serverless-lifecycle-and-proxy.md).
