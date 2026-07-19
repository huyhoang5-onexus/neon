# 18. Operating and Observing Neon

After Harbor Bank's 11:07 failover, a client reports that a simple balance `SELECT` sometimes takes thirty seconds. CPU is low. The replacement `ledger-primary` accepts connections, all surviving storage processes answer health checks, and no disk is full. In a monolithic database, that evidence might point toward locks or a bad query plan. In Neon, the missing page may be waiting for the newly attached pageserver to ingest WAL, download a cold layer, search an amplified layer map, or launch WAL redo. A green process light cannot tell those stories.

Operating Neon means observing *progress across boundaries*. Process health matters, but the decisive signals are LSN movement, queue growth, storage residency, background-work debt, and the state transitions of tenants and shards. Good dashboards reconstruct the same end-to-end narrative that this book has followed: client to compute, compute to safekeeper quorum, safekeeper to pageserver, pageserver to remote storage, and controller intent to observed placement.

## Configuration is part of the evidence

Before reading metrics, establish which configuration is actually active. A pageserver reads `pageserver.toml`; values passed with `-c` override file values. It also has default tenant configuration and persisted per-tenant configuration. The storage controller may apply pan-cluster tenant settings and location modes. A value seen in one file is therefore not proof that a running tenant uses it.

The implementation is a better reference than the older settings catalog. Process-level parsing lives in [`pageserver/src/config.rs`](../pageserver/src/config.rs), shared TOML models in [`libs/pageserver_api/src/config.rs`](../libs/pageserver_api/src/config.rs), and per-tenant merging in [`pageserver/src/tenant/config.rs`](../pageserver/src/tenant/config.rs). [`docs/settings.md`](../docs/settings.md) explains the broad mechanism but does not enumerate every current field.

Treat ignored configuration as a defect. The pageserver intentionally tolerates some unknown fields for rolling compatibility, logs them, and exposes `pageserver_config_ignored_items`. That makes an old option less likely to prevent startup, but it can also leave an operator believing a safety or performance limit is active when it is not. Alert on unexpected ignored items after deployments.

Configuration changes deserve the same review as code changes. `no_sync`, development authentication, a shorter GC horizon, or a larger lag threshold may make a lab convenient while invalidating a production assumption. Record the build revision, rendered configuration, tenant overrides, and secret version alongside every incident timeline.

## Health, readiness, and useful work

Component HTTP servers expose small operational endpoints in addition to their management APIs. Pageservers and safekeepers expose `/metrics` and profiling endpoints; their service status is available under `/v1/status`. The storage controller distinguishes `/status` from `/ready`, and also exposes `/metrics`, `/profile/cpu`, and `/profile/heap`. The proxy has a separate metrics server. Exact routes are defined in the component HTTP source and OpenAPI files rather than one global API.

A health check should answer a narrow question: is this process alive enough for the supervisor not to kill it? Readiness asks whether a load balancer or orchestrator should send it work. Neither proves that a particular tenant is active, its timeline has caught up, or its shard is attached at the newest generation. Those are entity-level conditions.

This distinction prevents destructive feedback loops. A pageserver that is still loading thousands of tenants may be alive but not ready for normal traffic. Killing it because startup is slow restarts the work and can make recovery impossible. Conversely, leaving it in rotation because `/metrics` responds can send computes to tenant slots that are attaching or broken. Supervisors, load balancers, and tenant routers need separate predicates.

## Build an LSN telescope

The most useful first dashboard follows one tenant and timeline through its sequence positions. On compute, PostgreSQL functions expose insert, write, and flush LSNs. On safekeepers, monitor `safekeeper_flush_lsn`, `safekeeper_commit_lsn`, `safekeeper_backup_lsn`, pageserver feedback, and term. On pageserver, monitor `pageserver_last_record_lsn`, `pageserver_disk_consistent_lsn`, projected or visible remote-consistent progress, WAL receiver state, and wait-for-LSN latency.

Do not flatten these into one “replication lag” number. Each gap has a different owner:

* Compute flush minus safekeeper commit points toward proposer, quorum, network, or safekeeper disk latency.
* Safekeeper commit minus pageserver last record points toward source selection, WAL transport, decode, or ingestion.
* Pageserver last record minus disk consistency points toward layer freezing and local flush.
* Disk or processed progress minus remote consistency points toward upload ordering, object storage, or generation validation.

The gaps are expected to be nonzero and bursty. Alerting should combine magnitude, duration, traffic, and queue or disk pressure. A quiet tenant with an unchanged LSN is healthy; a hot tenant with a widening gap and growing retained WAL is not.

Because metric scrapes are independent, use rates and sustained relationships. A single scrape cannot provide a distributed snapshot. For forensic work, fetch component status JSON close together, retain timestamps, and correlate with structured logs using tenant ID, timeline ID, shard ID, request ID, and session ID.

## Observe the read path as a pipeline

When query latency rises, first decide whether time is inside PostgreSQL or below its storage manager. The pageserver exports command counts and `pageserver_smgr_query_seconds`, wait-for-LSN counts and durations, on-demand download counts and bytes, layers-per-read and deltas-per-read distributions, WAL-redo duration, page-cache hits, and throttling waits. The exact names are registered in [`pageserver/src/metrics.rs`](../pageserver/src/metrics.rs).

These signals form a decision tree. High wait-for-LSN time with growing ingest lag is a freshness problem. High on-demand downloads with a stable LSN is a residency or cache-pressure problem. Many layers or deltas per read suggests read amplification and compaction/image debt. Long redo with many records per reconstruction suggests insufficient image coverage. Throttling time means the system is deliberately protecting a constrained resource. A high PostgreSQL buffer or local-file-cache hit rate can hide all of these until a working set turns over, so test cold and warm behavior separately.

Aggregate percentiles can conceal one large tenant. Per-tenant labels improve diagnosis but create metric cardinality and memory costs. Neon deliberately keeps some fine-grained metrics global. A practical monitoring system begins with fleet-safe aggregates, then uses status APIs and temporary targeted queries during an incident instead of permanently labeling every operation with every database object.

## Observe ingestion, durability, and retention debt

Safekeeper metrics tell two related stories. The consensus story uses connected computes, proposer/acceptor messages, term, flush LSN, commit LSN, WAL receiver queue depth, and fsync time. The retention story uses pageserver feedback, remote-consistent LSN, backup LSN, removed segments, disk bytes, backup errors, and storage-limit errors. A safekeeper can be perfectly healthy as a process while one timeline consumes its disk because downstream progress stopped.

Pageserver ingestion metrics count received bytes and records, committed values, WAL receiver switches, and active managers. Remote timeline client metrics count calls and bytes started versus finished. Upload activity without index progress may be normal while a barrier waits for layers, but a persistent divergence signals debt. Deletion-queue submitted, validated, executed, dropped, and remote-error counters reveal a different kind of debt: remote objects that are no longer referenced but cannot yet be safely reclaimed.

Capacity alerts should lead hard failures. Track resident physical size, remote physical size, ephemeral layer bytes, layer counts, page-cache occupancy, local filesystem free space, and safekeeper WAL disk usage. Pageserver eviction can recover cache space only if required layers are safely remote. Safekeeper trimming can recover WAL space only when backup and pageserver feedback permit it. “Disk almost full” without those prerequisite signals is too late to choose a safe remedy.

## Observe controller convergence

The storage controller adds another state machine. Monitor node availability and scheduling policy, outstanding and long reconciliations, reconcile outcomes, compute-hook retries, heartbeat freshness, shard placement, secondary lag, and drain/fill progress. Existing data traffic can look healthy while administrative convergence is stuck, leaving the next node failure without a warm destination.

The most valuable controller invariant is the difference between intent and observation. A migration request returning successfully may mean it was accepted, not that compute has switched and the old attachment has become secondary. Operator tools should expose the current generation and all locations, and automation should wait for the intended terminal state with a timeout rather than sleep for a guessed duration.

Controller PostgreSQL needs ordinary database monitoring too: availability, connection errors, transaction latency, backup age, restore tests, and storage growth. Its data volume may be small, but its generation history is safety-critical. A controller that cannot reach the database should stop making progress rather than improvise placement.

Harbor Bank's HA dashboard must show failure domains, not just healthy-process totals. It should make visible that one safekeeper resides in each of `az-a`, `az-b`, and `az-c`; that the attached pageserver and warm secondary locations do not share a zone; that the regional object store is reachable from survivors; and that `az-b` and `az-c` have enough spare compute, pageserver, network, and replay capacity to absorb `az-a`. A fleet can have three green safekeepers and two green pageservers yet still have no zone-level resilience if placement collapses them into one fault domain.

Economics needs a different dashboard. Business-hour CPU and connection demand may cause the external scheduler to resize `ledger-primary`, while `risk-model-test` can suspend when idle. Those policies should not consume the capacity reserved for failure recovery or silently move all critical replicas into the cheapest zone. Scale events and HA placement changes share infrastructure but deserve separate objectives and alerts.

## Logs and traces carry the nouns

Neon uses Rust `tracing` spans to attach tenant, timeline, shard, request, and operation context. The repository's logging rule is simple: log an error where it is handled, not at every propagation layer. An `anyhow` context chain should explain the operation from high level to low level without repeating “could not” at every frame. [`docs/error-handling.md`](../docs/error-handling.md) documents both conventions and the meaning assigned to error levels.

An `ERROR` is intended to require investigation. A `WARN` reports an unexpected condition from which the operation continued. Integration tests scan pageserver logs and fail on unapproved warnings and errors, which prevents normal background noise from silently redefining those levels. Production alerting can only rely on severity if engineers preserve that discipline.

Prefer structured logs, stable IDs, and explicit state transitions over parsing prose. During a cross-component incident, start from a client or proxy session/request ID, add endpoint and tenant identity, then follow timeline and LSN. OpenTelemetry support in `libs/tracing-utils` and compute logging can export spans, but trace sampling does not replace durable metrics for rare correctness events.

## Profiles are a question, not a dashboard

Rust services provide ad hoc CPU and heap profiles using the common handlers described in [`docs/rfcs/040-profiling.md`](../docs/rfcs/040-profiling.md). A short CPU profile can be requested as pprof or SVG; heap profiles use jemalloc sampling. Profiling is appropriate after metrics identify a resource bottleneck, not as a first response to every slow query.

For example, on a trusted administrative network:

```bash
curl -fsS 'http://127.0.0.1:9898/profile/cpu?seconds=5&format=svg' \
  -o pageserver-cpu.svg

curl -fsS 'http://127.0.0.1:9898/profile/heap?format=pprof' \
  -o pageserver-heap.pb.gz
```

Do not expose profiling or management endpoints to untrusted networks merely because a particular handler is unauthenticated in source. Profiles consume resources and reveal implementation details. Put them behind network policy, rate limits, and an operator access path.

## Consumption metrics are not Prometheus metrics

Neon also produces metering events such as written size, logical size, remote storage size, synthetic size, and proxy I/O. These events have absolute or incremental semantics and idempotency keys so a billing pipeline can deduplicate them. They are described in [`docs/consumption_metrics.md`](../docs/consumption_metrics.md).

Do not use a delayed billing event as a health probe, and do not calculate a bill by summing gauges that are absolute. Likewise, Prometheus counters optimized for operations may not have the identity and delivery guarantees required for billing. The two systems observe related quantities for different contracts.

## A compact first-response method

When an alert fires, preserve evidence before changing limits or restarting processes. Identify the affected tenant, timeline, and shard; establish the newest acknowledged or requested LSN; compare quorum, ingestion, local, and remote progress; then inspect the queue and resource immediately after the first stalled boundary. Check controller placement and generation before moving a tenant. Finally, decide whether the incident is a correctness risk, an availability failure, or performance debt. Those categories require different urgency and different safe actions.

For the 11:07 incident, the first availability signals should form one timeline: `az-a` failure detected; old proxy route rejected; two surviving safekeepers confirmed as a quorum; a newer pageserver attachment generation issued in another zone; WAL catch-up completed through the chosen LSN; replacement compute became ready; and proxy traffic moved. Separately record the highest transfer LSN acknowledged before failure and verify that it is visible after recovery. The first series explains RTO. The latter check supplies evidence for the zero-RPO claim about acknowledged transfers. Neither proves that every client received its response; ambiguous outcomes still require idempotent application reconciliation.

Restarts are not neutral. A pageserver restart may discard work not yet represented by the remote index and force WAL reingestion. A cold placement may download substantial data. A controller restart reconstructs observations. Capture profiles, status, configs, and relevant log windows first when the system is stable enough to do so.

## Lab: correlate a write and a cold read

**Validation status: not run in this workspace.** Run this only after completing the local build in Chapter 19. The default `cargo neon` environment uses development settings, including unsafe no-sync choices, so it demonstrates observability rather than production durability.

After starting a tenant and endpoint, record a PostgreSQL LSN:

```sql
CREATE TABLE observation_lab(id bigint PRIMARY KEY, payload text);
INSERT INTO observation_lab
SELECT g, repeat('x', 500) FROM generate_series(1, 10000) AS g;
SELECT pg_current_wal_flush_lsn();
```

Then scrape the local services. Default ports can change; confirm them in `.neon/config` and the generated pageserver files before using these examples.

```bash
curl -fsS http://127.0.0.1:9898/metrics > /tmp/pageserver.metrics
curl -fsS http://127.0.0.1:7676/metrics > /tmp/safekeeper.metrics

rg '^(pageserver_(last_record_lsn|disk_consistent_lsn|wait_lsn|ondemand_download|layers_per_read)|safekeeper_(commit_lsn|flush_lsn|remote_consistent_lsn|disk_usage_bytes))' \
  /tmp/pageserver.metrics /tmp/safekeeper.metrics
```

Restart only the compute, execute a scan of `observation_lab`, and scrape again. Explain every metric that changed by placing it on the read or write pipeline. If a name is absent, find its current registration in component `metrics.rs` rather than weakening the exercise with a fuzzy match.

## Source trail

Configuration begins in [`pageserver/src/config.rs`](../pageserver/src/config.rs) and [`pageserver/src/tenant/config.rs`](../pageserver/src/tenant/config.rs). Metrics are registered in each component's `metrics.rs`, especially [`pageserver/src/metrics.rs`](../pageserver/src/metrics.rs) and [`safekeeper/src/metrics.rs`](../safekeeper/src/metrics.rs). Operational endpoint routing is in component HTTP modules. Logging practice is in [`docs/error-handling.md`](../docs/error-handling.md); profiling and metering have their own RFC/document linked above.

Next: [19. Building, Running, and Testing](19-building-running-and-testing.md).
