# 21. Guided Source Tour

The Neon repository is large enough that opening it at random is a poor way to learn it. A better guide is one page changed by Harbor Bank's `transfer-742`. Follow that page from PostgreSQL into the write quorum, through WAL ingestion and remote storage, and back into a replacement compute after the 11:07 failure. The directories then stop looking like unrelated services and start looking like stages in one protocol.

This tour is intentionally selective. It does not catalogue every crate or executable, and filenames will continue to evolve after this book is written. Its goal is to teach a repeatable way to find the code behind an invariant. We will trace the transaction that debits `acct-1001` by 25,000 cents, credits `acct-2002`, and inserts the `transfer-742` ledger row, followed by a cold balance `SELECT` that needs one of those pages at a particular LSN.

## Read the repository as several programs

The root [`Cargo.toml`](../Cargo.toml) defines a large Rust workspace, but Neon is not a Rust-only application. The [`Makefile`](../Makefile) builds Rust services together with patched PostgreSQL and C extensions. [`pgxn/neon`](../pgxn/neon) contains code that runs inside PostgreSQL, while [`test_runner`](../test_runner) contains the Python integration harness that assembles the processes into disposable clusters. Protocol definitions and shared types live under [`libs`](../libs), and architectural arguments live under [`docs/rfcs`](../docs/rfcs).

To answer “fork, extension, or shim?” from source rather than labels, follow the build boundary first. [`.gitmodules`](../.gitmodules) identifies the supported PostgreSQL trees as Neon-maintained branches; [`postgres.mk`](../postgres.mk) builds those trees into `pg_install/v*`; and the `neon-pg-ext-*` rules in [`Makefile`](../Makefile) compile [`pgxn`](../pgxn) against each matching installation. Then compare [`docs/core_changes.md`](../docs/core_changes.md), which catalogs behavior that still needs a PostgreSQL patch, with [`pgxn/neon/README.md`](../pgxn/neon/README.md) and `_PG_init` in [`pgxn/neon/neon.c`](../pgxn/neon/neon.c), which show the much larger body of integration code loaded through PostgreSQL's extension framework. Finally, trace `shared_preload_libraries = 'neon'` and `CREATE EXTENSION neon` separately through [`compute_tools`](../compute_tools): the first activates early process-wide behavior, while the second installs per-database SQL objects.

Those boundaries suggest a useful reading order. Begin with a service's `main.rs` or a PostgreSQL hook registration point to learn who owns the process. Follow shared protocol types across the network boundary. Read the receiving handler and the state object it mutates. Finally, find an integration test that makes the boundary fail. The test often explains the real contract more clearly than a module name does.

Documentation needs one caution. An RFC records a design decision at a moment in time; it is not automatically a description of the current binary. Treat it as the explanation of *why*, then verify names, defaults, and state transitions in current code and tests. This matters particularly for sharding and storage-controller work, where the implementation has continued to develop after early RFCs.

## Scene one: `ledger-primary` is born

Before the transfer can run, `ledger-primary` must become a valid PostgreSQL instance. Start at [`compute_tools/src/bin/compute_ctl.rs`](../compute_tools/src/bin/compute_ctl.rs). Its module-level description is unusually valuable: `compute_ctl` receives a compute specification, prepares PGDATA, starts PostgreSQL, configures catalog objects, monitors activity, and handles termination. The executable's orchestration soon leads into [`compute_tools/src/compute.rs`](../compute_tools/src/compute.rs), where `ComputeNode` owns the lifecycle state machine.

Search for `start_compute` rather than reading the 1,000 preceding lines serially. The method exposes the cold-start critical path and the preparation work that can happen concurrently. Search next for `sync_safekeepers`. A primary cannot ask the pageserver for a consistent bootstrap until it knows the authoritative end of WAL, but the ordinary walproposer lives inside PostgreSQL, which has not started yet. [`compute_tools/src/sync_sk.rs`](../compute_tools/src/sync_sk.rs) and the standalone mode in [`pgxn/neon/walproposer_pg.c`](../pgxn/neon/walproposer_pg.c) bridge that cycle.

The selected LSN becomes an argument to the pageserver's basebackup command. The request enters through [`pageserver/src/page_service.rs`](../pageserver/src/page_service.rs), while [`pageserver/src/basebackup.rs`](../pageserver/src/basebackup.rs) constructs a sparse bootstrap archive. Then `compute_ctl` writes Neon-specific PostgreSQL settings and launches the patched server. At this point we have already crossed four implementation domains: Rust lifecycle code, a PostgreSQL C integration, a network protocol, and pageserver storage. That is normal in this repository.

## Scene two: an update becomes durable WAL

The application changes two account rows and inserts one transfer row in a PostgreSQL transaction. PostgreSQL buffer management and WAL generation remain recognizable PostgreSQL, so Neon does not reimplement SQL execution or MVCC. The important system boundary appears when PostgreSQL must make WAL durable. Begin at [`pgxn/neon/walproposer_pg.c`](../pgxn/neon/walproposer_pg.c), the adapter between PostgreSQL callbacks and the proposer state machine. The protocol logic itself is in [`pgxn/neon/walproposer.c`](../pgxn/neon/walproposer.c), with shared Rust-facing definitions under [`libs/walproposer`](../libs/walproposer).

Do not try to understand the proposer by following every callback on the first pass. Track three values: the term or generation that selects one history, the end of WAL available from the proposer, and the commit LSN acknowledged by a quorum. Ask at each transition whether a value is local observation, quorum evidence, or a promise sent back to PostgreSQL. This prevents a common mistake: equating “one safekeeper wrote these bytes” with “the transaction is committed.”

On the receiving side, [`safekeeper/src/wal_service.rs`](../safekeeper/src/wal_service.rs) accepts PostgreSQL replication connections and dispatches protocol work. [`safekeeper/src/handler.rs`](../safekeeper/src/handler.rs) coordinates a connection with the tenant timeline. The timeline state is centered in [`safekeeper/src/timeline.rs`](../safekeeper/src/timeline.rs); local WAL persistence and durable metadata are separated into [`safekeeper/src/wal_storage.rs`](../safekeeper/src/wal_storage.rs) and [`safekeeper/src/control_file.rs`](../safekeeper/src/control_file.rs). [`safekeeper/src/send_wal.rs`](../safekeeper/src/send_wal.rs) serves WAL onward to consumers.

That file sequence reveals an architectural distinction worth preserving in your notes. Safekeeper local disk holds a replicated log and control state; it is not the long-term page store. A quorum makes a commit durable against the assumed safekeeper failures. Pageservers subsequently turn that WAL into versioned page history and upload layers to object storage. The write acknowledgment and the archival transformation are related by LSN, but they are not one synchronous action.

## Scene three: WAL becomes page history

Safekeepers advertise timeline state through the storage broker. Start with the schema in [`storage_broker/proto/broker.proto`](../storage_broker/proto/broker.proto), then compare the publisher in [`safekeeper/src/broker.rs`](../safekeeper/src/broker.rs) with the pageserver receiver in [`pageserver/src/tenant/timeline/walreceiver.rs`](../pageserver/src/tenant/timeline/walreceiver.rs). The broker helps participants discover current state; it does not replace safekeeper quorum or object-storage durability.

The pageserver's receiver selects an appropriate safekeeper connection and consumes interpreted record batches. In the current path, the safekeeper-side sender in [`safekeeper/src/send_interpreted_wal.rs`](../safekeeper/src/send_interpreted_wal.rs) uses the version-aware decoder under [`libs/wal_decoder`](../libs/wal_decoder); the pageserver does not independently decode the same raw stream on this ordinary ingest path. [`pageserver/src/walingest.rs`](../pageserver/src/walingest.rs) maps the interpreted PostgreSQL effects into key--value updates. The current mutable layer belongs to a timeline represented by [`pageserver/src/tenant/timeline.rs`](../pageserver/src/tenant/timeline.rs). Our heap page is now a key with a new value at an LSN; relation size, visibility information, and other affected state may produce additional key updates.

Follow the background path next. [`pageserver/src/l0_flush.rs`](../pageserver/src/l0_flush.rs) turns recent ephemeral-file-backed updates into immutable level-zero delta layers. [`pageserver/src/tenant/timeline/compaction.rs`](../pageserver/src/tenant/timeline/compaction.rs) and the layer manager in [`pageserver/src/tenant/timeline/layer_manager.rs`](../pageserver/src/tenant/timeline/layer_manager.rs) reorganize those files and create image layers. The remote client in [`pageserver/src/tenant/remote_timeline_client.rs`](../pageserver/src/tenant/remote_timeline_client.rs) and its [`upload`](../pageserver/src/tenant/remote_timeline_client/upload.rs) module serialize object-store mutations through an upload queue. The index in [`pageserver/src/tenant/remote_timeline_client/index.rs`](../pageserver/src/tenant/remote_timeline_client/index.rs) describes which layer set is authoritative.

When reading this code, keep local and remote truth separate. A layer can exist on local SSD before its upload is durable. Its object can be uploaded before an index makes the new set authoritative. Deletion is delayed and generation-fenced because a stale process must not erase objects referenced by a newer attachment. Chapter 17's recovery cases become much easier to reason about once every log message is assigned to one of those stages.

## Scene four: a cold balance read asks for the page

Later, perhaps on the replacement `ledger-primary` in `az-b`, the application reads an account balance. PostgreSQL misses in shared buffers and in Neon's local file cache. The Neon storage-manager hooks begin in [`pgxn/neon/pagestore_smgr.c`](../pgxn/neon/pagestore_smgr.c). The established ordinary read path uses the backend-local C implementation in [`pgxn/neon/communicator.c`](../pgxn/neon/communicator.c), whose bounded in-flight ring pipelines and prefetches page work. A newer Rust communicator worker exists under [`pgxn/neon/communicator/src`](../pgxn/neon/communicator/src), but its presence must not be read as though ordinary reads already pass through one combined C-and-Rust path in this snapshot.

The wire model is easiest to see in [`libs/pageserver_api/src/pagestream_api.rs`](../libs/pageserver_api/src/pagestream_api.rs). Tenant and timeline identity are negotiated when the pagestream connection is established. An individual GetPage request then carries PostgreSQL relation, fork, and block identity plus a target LSN and a lower `not_modified_since` boundary; the pageserver maps that physical identity to a Neon key. The established path uses a libpq-style pagestream protocol; [`pageserver/page_api/proto/page_service.proto`](../pageserver/page_api/proto/page_service.proto) also defines the newer gRPC page API. Read the protocol type before the server handler so field-level invariants are visible.

Both paths converge in [`pageserver/src/page_service.rs`](../pageserver/src/page_service.rs). From there, timeline lookup descends through [`pageserver/src/tenant/timeline.rs`](../pageserver/src/tenant/timeline.rs) and [`pageserver/src/tenant/storage_layer.rs`](../pageserver/src/tenant/storage_layer.rs). If an indexed layer is absent locally, [`pageserver/src/tenant/remote_timeline_client/download.rs`](../pageserver/src/tenant/remote_timeline_client/download.rs) fetches it. Delta records may require PostgreSQL-aware redo, whose coordination starts in [`pageserver/src/walredo.rs`](../pageserver/src/walredo.rs). The reconstructed 8 KiB page returns to PostgreSQL and can enter its ordinary buffer cache.

This read trace provides a practical debugging spine. A slow query may be waiting in PostgreSQL, the communicator queue, pageserver request admission, a local layer read, an object download, or WAL redo. Search the metrics beside each boundary instead of treating “pageserver latency” as one indivisible number.

## Scene five: placement changes around the data

The storage controller operates above individual reads and writes. Its entry point is [`storage_controller/src/main.rs`](../storage_controller/src/main.rs), and [`storage_controller/src/http.rs`](../storage_controller/src/http.rs) is the route map. Handlers are deliberately not the whole design. Durable rows live behind [`storage_controller/src/persistence.rs`](../storage_controller/src/persistence.rs); desired topology and cluster-wide decisions live in [`storage_controller/src/service.rs`](../storage_controller/src/service.rs); [`storage_controller/src/scheduler.rs`](../storage_controller/src/scheduler.rs) chooses placements; and [`storage_controller/src/reconciler.rs`](../storage_controller/src/reconciler.rs) performs network operations until observed state matches intent. [`storage_controller/src/compute_hook.rs`](../storage_controller/src/compute_hook.rs) is the boundary through which compute routing learns a new shard placement.

Trace one migration by writing two columns on paper: intent and observed state. Each controller action should move one observed fact toward intent, advance a generation before a new writer is authoritative, or notify a dependent system. If an action seems to do none of those things, inspect the enclosing state transition. This technique is far more effective than reading the large `Service` implementation top to bottom.

Do not infer a hosted deployment architecture from [`control_plane`](../control_plane). That crate provides `neon_local`, the developer orchestrator used by this book's labs. The hosted cloud control plane is outside this repository. The storage controller is real storage-plane software, but a self-hosted system must provide deployment, identity, compute-hook, and policy integrations around it.

Use Harbor Bank's 11:07 event as a second source-navigation spine. `az-a` loses `ledger-primary`, safekeeper A, and the attached pageserver; safekeepers B and C retain the quorum. Trace the newer WAL term through [`libs/walproposer`](../libs/walproposer) and [`safekeeper/src`](../safekeeper/src), then trace the new pageserver attachment generation through controller persistence and reconciliation. Finally, follow stale-route invalidation in [`proxy/src/proxy/connect_compute.rs`](../proxy/src/proxy/connect_compute.rs). You will encounter a deliberate blank between storage recovery and compute creation: the external production scheduler that starts a replacement in `az-b` or `az-c` is not implemented here. That absence is itself an important architectural boundary, not permission to assume automatic failover.

## Tests are executable maps

After tracing a path statically, find the smallest integration test that crosses it. [`test_runner/regress/test_normal_work.py`](../test_runner/regress/test_normal_work.py) is a useful first map because it starts a local environment and performs ordinary database work. [`test_runner/regress/test_wal_acceptor.py`](../test_runner/regress/test_wal_acceptor.py) stresses safekeeper behavior; [`test_runner/regress/test_pageserver_restart.py`](../test_runner/regress/test_pageserver_restart.py) makes pageserver recovery observable; and [`test_runner/regress/test_sharding.py`](../test_runner/regress/test_sharding.py) exposes routing and split behavior.

Read fixtures as part of the product. [`test_runner/fixtures/neon_fixtures.py`](../test_runner/fixtures/neon_fixtures.py) shows which processes are started, which ports and configuration files are generated, and how test code reaches management APIs. A convenient helper can hide several real state transitions, so step into it whenever a test assertion seems magically connected to a cluster event.

Here is a small static-navigation lab:

```bash
rg -n 'start_compute|sync_safekeepers' \
  compute_tools/src pgxn/neon

rg -n 'PagestreamGetPageRequest|GetPageRequest' \
  pgxn/neon libs/pageserver_api/src pageserver/src/page_service.rs

rg -n '^def test_.*(restart|shard|normal)' \
  test_runner/regress

git log -S 'PagestreamGetPageRequest' -- \
  libs/pageserver_api/src pageserver/src pgxn/neon
```

For each result, record the caller, the network or persistence boundary, the state owner, and one test of its failure behavior. Then repeat the exercise for one LSN such as `commit_lsn`, `disk_consistent_lsn`, or `remote_consistent_lsn`. The same name can be carried by several components, but its evidence and operational meaning change at each boundary.

**Validation status:** the source paths and search terms in this chapter were checked against this checkout. The build and integration tests were not run here; Chapter 19 explains the missing local prerequisites and gives the supported commands.

## A durable reading method

When the implementation surprises you, resist explaining it from one file. First identify the invariant in prose. Then locate the protocol type, producer, consumer, durable state, and failure test. Use `git log -S` or `git blame` only after you understand the current shape; history is most useful when answering a precise question. Finally, return to the relevant RFC for the trade-off that produced the design.

That method scales beyond this tour. Authentication can be followed from token claims to middleware and authorization checks. Garbage collection can be followed from branch and lease inputs to a cutoff, layer rewrite, remote-index update, and delayed deletion. Metrics can be followed backward from an alert to the exact state transition that changes them. The repository becomes approachable when every search is attached to an invariant rather than a directory name.

## Source trail

The complete build and local-run entry points are in [`README.md`](../README.md) and [`Makefile`](../Makefile). The separation argument begins in [`docs/separation-compute-storage.md`](../docs/separation-compute-storage.md), with design history under [`docs/rfcs`](../docs/rfcs). The executable path used in this tour runs through [`compute_tools`](../compute_tools), [`pgxn/neon`](../pgxn/neon), [`safekeeper`](../safekeeper), [`pageserver`](../pageserver), [`storage_controller`](../storage_controller), and [`test_runner`](../test_runner). Shared wire and storage types are under [`libs`](../libs).

Next: [22. Trade-offs and the Questions That Remain](22-tradeoffs-and-next-questions.md). Afterward, choose another transaction and trace it through the system yourself.
