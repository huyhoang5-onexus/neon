# 15. Serverless Lifecycle and Proxy

Hours have passed since Harbor Bank's `risk-model-test` branch last ran a fraud-analysis rehearsal. Its compute has been suspended, its PostgreSQL processes are gone, and its disposable caches may be gone with them. Then an analyst opens a new connection. Production is different: the bank may keep `ledger-primary` warm because its transfer-latency and availability objectives do not permit wake-on-demand delay.

To the client this still begins like PostgreSQL: open a TLS connection, send startup parameters, authenticate, and wait for `ReadyForQuery`. Behind that familiar exchange, Neon may need to identify an endpoint, authorize the caller, locate or start compute capacity, reconstruct a PostgreSQL data directory at the correct WAL position, and connect the two sockets.

This is the serverless lifecycle in one sentence:

> The proxy turns connection demand into a routed PostgreSQL session, while an external control plane turns endpoint policy into compute capacity.

The division matters. This repository contains the proxy, compute bootstrapper, activity monitor, and termination API. It does not contain all hosted-Neon scheduling policy. In particular, the rule that decides *when* an endpoint has been idle long enough to suspend belongs to the production control plane outside this repository.

The same bootstrap machinery serves three policies that should not be confused. A development or reporting compute can suspend when idle for better economics. `ledger-primary` can be replaced with a larger compute as business-hour traffic rises and a smaller one when the burst ends. After a failure, a new production compute can be started in a surviving availability zone. Scale-to-zero, resize, and failover share mechanisms, but the bank chooses them for different reasons and can keep critical production capacity continuously provisioned.

## The proxy is the stable front door

An application should not need to know which compute VM currently serves its endpoint—or whether one exists. It connects to a stable proxy address. [`proxy/src/proxy/mod.rs`](../proxy/src/proxy/mod.rs) `handle_client` orchestrates the session.

The proxy first determines the logical endpoint. In the preferred path, endpoint identity comes from the TLS Server Name Indication hostname. It can also be carried in PostgreSQL startup options, such as an `endpoint` option, with legacy compatibility paths for clients that cannot provide SNI. The database name and PostgreSQL role are separate identities: an endpoint chooses the compute, a database chooses a catalog within it, and a role chooses authorization within that catalog.

Before waking compute, the proxy authenticates the client and checks endpoint policy. It obtains access-control information and the role's password verifier from a control-plane API, applies IP or private-network restrictions and rate limits, and performs PostgreSQL authentication. Chapter 16 examines why this is an authentication-terminating proxy rather than an unauthenticated TCP relay.

Only after the client has proved its identity does the proxy spend resources on compute. That order helps prevent unauthenticated connection attempts from becoming an inexpensive way to wake endpoints.

## From endpoint identity to a running node

The proxy's control-plane client in [`proxy/src/control_plane/client/cplane_proxy_v1.rs`](../proxy/src/control_plane/client/cplane_proxy_v1.rs) maintains a cache of compute connection information. If the endpoint was used recently, the cached address may still be valid and no wake API round trip is required.

Cold or stale cases call the control plane's `wake_compute` endpoint. A per-endpoint lock collapses concurrent misses: if one hundred clients arrive for the same sleeping endpoint, they should share one wake result instead of asking the control plane to provision one hundred nodes. A separate wake rate limiter bounds abuse and overload.

“Wake” is intentionally an abstract operation from the proxy's point of view. The control plane may resume existing capacity, assign a warm empty worker, or provision a new worker according to hosted policy. The response supplies connection information such as the compute address and server name. Those orchestration choices are not implemented by the proxy and should not be inferred from this repository alone.

Cached connection information inevitably races with lifecycle changes. [`proxy/src/proxy/connect_compute.rs`](../proxy/src/proxy/connect_compute.rs) first tries the cached node once. If connection fails with an error classified as wakeable, it invalidates the entry, obtains fresh information, and retries. [`proxy/src/proxy/connect_auth.rs`](../proxy/src/proxy/connect_auth.rs) applies a similar one-time refresh when the socket connects but authentication indicates that the address belongs to stale or replaced compute state. Retryable control-plane errors are handled in [`proxy/src/proxy/wake_compute.rs`](../proxy/src/proxy/wake_compute.rs).

These bounded retries handle routine races—node replacement, DNS propagation, or a compute that stopped just after being cached—without turning every failure into an infinite reconnect loop. Non-retryable authentication or policy errors return promptly to the client.

## compute_ctl receives a specification

On the chosen machine, [`compute_tools/src/bin/compute_ctl.rs`](../compute_tools/src/bin/compute_ctl.rs) wraps the PostgreSQL postmaster. It can start with a JSON specification or obtain configuration through its HTTP API. An empty pooled worker can expose the API in `Empty` state and wait for `/configure`; a newly launched worker can begin with its specification already available.

The specification joins control-plane identity to data-plane locations. It contains tenant and timeline IDs, endpoint and project metadata, PostgreSQL mode, pageserver shard connection strings, safekeeper membership, storage authentication material, user configuration, extension information, and desired roles and databases. `compute_ctl` does not discover a database by scanning a local disk. It is told which remote history to attach and how this incarnation should behave.

`ComputeNode::start_compute` in [`compute_tools/src/compute.rs`](../compute_tools/src/compute.rs) is explicitly optimized as a cold-start critical path. It runs independent preparation concurrently where possible: TLS material, preloaded extension downloads, PGDATA preparation, swap or disk-quota changes, and supporting services. PostgreSQL cannot start until the required preparation tasks finish.

## Electing the point of history

Every compute start is fresh. `create_pgdata` removes and recreates the data directory rather than trusting leftovers from a previous assignment. Before a primary can download bootstrap files, however, it needs an LSN at which those files are consistent.

That creates a chicken-and-egg problem. The normal walproposer runs inside PostgreSQL, but PostgreSQL cannot start until PGDATA is prepared, and PGDATA cannot be prepared until Neon knows the authoritative end of WAL. `compute_ctl` solves it by invoking the patched PostgreSQL binary in a standalone `--sync-safekeepers` mode. The embedded proposer conducts an election, synchronizes divergent safekeeper logs as necessary, propagates the commit point, and prints the elected LSN.

There is a fast status path when the safekeepers are already synchronized; otherwise the full election runs with retries. The selected point must match the basebackup exactly. Later, the normal walproposer checks its elected start against the basebackup redo LSN and forces a restart if they disagree rather than run on a mixed history.

Replica and static modes choose differently. A replica asks for the latest replica bootstrap and then follows safekeeper WAL. A static compute uses its configured recovery target and protects that historical LSN with a lease. The common invariant is that bootstrap state and subsequent WAL interpretation refer to one timeline position.

## A basebackup without the database files

With the startup LSN chosen, compute_ctl requests a basebackup from the pageserver. [`pageserver/src/basebackup.rs`](../pageserver/src/basebackup.rs) describes it as a tarball of files needed to bootstrap a compute, not as PostgreSQL's `pg_basebackup` protocol.

By default, the tarball is slim. It creates the expected PGDATA directories and contains generated `pg_control`, configuration placeholders, transaction-status and other SLRU data unless lazy download is enabled, two-phase state, relation mapping and logical auxiliary state, unlogged initialization forks, and a bootstrap WAL segment. A read-replica flavor deliberately omits logical replication slots. Permanent heap and index relation contents are included only for an explicit full backup.

The pageserver also writes `neon.signal` and the legacy `zenith.signal`, recording the previous WAL position. Neon's PostgreSQL source-code fork recognizes that the generated files are already consistent at the supplied LSN and can start without locating an ordinary checkpoint record in the bootstrap segment. This is a core enabler of fast, sparse startup: there is no need to download every table before accepting work.

Back on compute, `prepare_pgdata` extracts the archive and writes generated configuration. The configuration names tenant and timeline, pageserver shards and stripe size, safekeepers and membership generation, compute mode, TLS settings, the privileged user role, remote extension service, and user-provided PostgreSQL parameters. Storage credentials are passed to the process through `NEON_AUTH_TOKEN` rather than embedded as ordinary database contents.

## Starting PostgreSQL and converging control state

`start_postgres` launches the patched server and waits until it is ready. Its shared-preload Neon extension installs the remote storage and WAL hooks described earlier. At this point PostgreSQL can open catalog and user relation pages on demand; the data directory need not be fully populated.

A primary has one more phase before compute_ctl marks it `Running`. `configure_as_primary` reconciles the desired roles, databases, extensions, and catalog migrations from the compute specification. This is not recovery of table data. PostgreSQL catalogs are themselves stored through the timeline, but hosted endpoint configuration may require catalog objects to converge with control-plane intent—for example, a newly requested role or database.

Only after this phase does the node advertise `Running`. Optional LFC prewarming can then begin, and periodic LFC offload can preserve useful working-set state for another incarnation. Prewarming is not a startup correctness dependency.

The proxy connects using the node information returned by the control plane and authenticates onward to PostgreSQL. During startup forwarding, it passes parameter-status and notice messages to the client. It substitutes its own cancellation key for PostgreSQL's backend key, retaining a mapping so a later cancel request can reach the correct compute connection. When PostgreSQL sends `ReadyForQuery`, the ordinary bidirectional session begins.

The analyst can now query `risk-model-test`, while a newly resized or recovered `ledger-primary` can serve `transfer-742`, balance reads, and statement generation. Because a compute incarnation is fresh, its first index and heap reads may traverse the cold-read path from Chapter 10. This is why “wake latency” and “first-query latency” are related but distinct: PostgreSQL may be ready before the workload's pages are warm.

## How an endpoint becomes idle

Once running, [`compute_tools/src/monitor.rs`](../compute_tools/src/monitor.rs) periodically observes PostgreSQL activity and updates `ComputeState.last_active`. It considers backend activity and user statistics, and it avoids declaring the database idle while work such as logical WAL sending, active subscriptions, or autovacuum requires the server.

The compute HTTP status exposes this observation. An external controller can compare it with the endpoint's suspension policy, grace periods, billing state, and other hosted signals. The policy decision itself is outside this repository. This boundary is worth stating precisely:

```text
compute monitor:  "The last meaningful activity I observed was T."
external control: "Policy says this endpoint may now be suspended."
compute_ctl:       "I will shut PostgreSQL down and report the final LSN."
```

The monitor is not a distributed lease and `last_active` is not by itself a correctness guarantee. It is an input to lifecycle policy. A controller must also coordinate new connection demand with suspension so the proxy's wake/retry path can resolve races.

Vertical autoscaling is separate. The VM monitor can request more resources under pressure or coordinate downscaling while a node remains alive. Scale-to-zero removes the PostgreSQL process; changing CPU or memory does not.

For Harbor Bank, ordinary business-hour scaling is a capacity policy, not the HA mechanism. The external scheduler may resize or replace `ledger-primary` before the traffic peak while ensuring that connection routing and WAL authority move coherently. HA additionally requires the cross-zone safekeeper and pageserver placement from Chapter 14, failure detection, reserved survivor capacity, and an application reconnect policy. A larger VM in one zone is still one failure domain.

## Graceful suspension

To stop a running compute, the controller calls the endpoint implemented in [`compute_tools/src/http/routes/terminate.rs`](../compute_tools/src/http/routes/terminate.rs). The handler changes lifecycle state, forwards a termination signal, and waits for compute state to become `Terminated` before returning the final flush LSN.

`compute_ctl` uses PostgreSQL fast shutdown via `SIGINT`. “Fast” here means disconnect clients and abort active transactions, but still perform orderly shutdown work including a shutdown checkpoint; it is not an immediate process kill. The shutdown checkpoint helps later replica startup recover transaction visibility state.

The walproposer participates in PostgreSQL's shutdown ordering and sends remaining locally flushed WAL. After a primary exits, compute_ctl runs safekeeper synchronization again and records the resulting LSN. That extra step reduces uncertainty and work on the next cold start. Once the authoritative WAL position is secure, the machine's PGDATA and caches can be discarded.

An abrupt VM loss skips these conveniences but uses the same correctness foundation. At 11:07, losing `az-a` takes `ledger-primary` and one of the three safekeepers. The two safekeepers in `az-b` and `az-c` still form a quorum and preserve the acknowledged WAL prefix. A configured recovery policy or operator must drive the storage-controller relocation and external scheduling steps. Once a surviving pageserver location is authoritative, the scheduler can start a replacement compute in a surviving zone, it can download a fresh basebackup at the elected LSN, and the routing integration can refresh the proxy's stale route. Graceful suspension improves latency and cleanliness; it is not the only failure mode the storage architecture can tolerate.

## Where cold-start time goes

The lifecycle exposes several independent latency components: proxy authentication and policy lookup, control-plane wake scheduling, machine readiness, safekeeper election, basebackup generation and transfer, extension download, PostgreSQL startup, catalog reconciliation, and first-page fetches. Treating them as one “database startup” number makes performance work difficult.

The code records phase-specific startup metrics, caches safe control-plane results, collapses duplicate wake calls, runs preparation concurrently, keeps the basebackup slim, and optionally prewarms page-cache state. Each optimization attacks a different term while preserving the same recovery invariant.

For application developers, connection pooling and sensible retry behavior remain valuable. A burst of hundreds of independent TLS and PostgreSQL handshakes is more work than one pooled connection becoming ready. The 11:07 failover cannot preserve backend sessions, temporary session state, or in-flight responses. For money movement, a connection lost after commit quorum but before the client received success creates an ambiguous outcome: Harbor Bank must reconnect, look up the transfer's durable idempotency key, and decide whether to return the existing result or execute a new transaction. Blindly repeating the debit would turn infrastructure recovery into a domain error. Neon preserves the acknowledged database history; it does not supply banking workflow correctness.

The apparent magic of a sleeping PostgreSQL database is therefore a composition of explicit protocols. The next chapter opens those boundaries and examines what is authenticated, what is trusted, and which identities travel on each connection.

## Further reading

The PostgreSQL documentation describes [server shutdown modes](https://www.postgresql.org/docs/17/server-shutdown.html) and [client connection startup](https://www.postgresql.org/docs/17/protocol-flow.html). Neon's lifecycle wraps those familiar behaviors with external routing and remote-storage bootstrap.

## Source trail

Proxy session orchestration starts in [`proxy/src/proxy/mod.rs`](../proxy/src/proxy/mod.rs), with wake caching in [`proxy/src/control_plane/client/cplane_proxy_v1.rs`](../proxy/src/control_plane/client/cplane_proxy_v1.rs) and bounded connection retries in [`proxy/src/proxy/connect_compute.rs`](../proxy/src/proxy/connect_compute.rs). The compute lifecycle is summarized in [`compute_tools/src/bin/compute_ctl.rs`](../compute_tools/src/bin/compute_ctl.rs) and implemented by `start_compute`, `prepare_pgdata`, `sync_safekeepers`, and `start_postgres` in [`compute_tools/src/compute.rs`](../compute_tools/src/compute.rs). Basebackup construction is in [`pageserver/src/basebackup.rs`](../pageserver/src/basebackup.rs); the fork reads `neon.signal` in [`src/backend/access/transam/xlog.c`](../vendor/postgres-v17/src/backend/access/transam/xlog.c) and selects the Neon recovery point in [`xlogrecovery.c`](../vendor/postgres-v17/src/backend/access/transam/xlogrecovery.c). Activity observation and termination are in [`compute_tools/src/monitor.rs`](../compute_tools/src/monitor.rs) and [`compute_tools/src/http/routes/terminate.rs`](../compute_tools/src/http/routes/terminate.rs). Startup performance coverage lives in [`test_runner/performance/test_compute_startup.py`](../test_runner/performance/test_compute_startup.py).

Next: [Chapter 16 — Protocols, APIs, and Security](16-protocols-apis-and-security.md).
