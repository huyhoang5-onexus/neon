# 91. References and Further Reading

This guide is a map for continuing beyond Neon 101. It separates three kinds of evidence that are easy to blur together: the source snapshot that says what this revision does, design documents that explain why a choice was made, and external material that teaches the underlying database or distributed-systems concept. Read them in that order when investigating current behavior. A compelling old RFC can explain an intention while still being wrong about today's type names, defaults, or execution path.

The book is pinned to repository commit `8f60b04da47ffefe0e52bda2440134b42874eb75`. Links into the repository therefore identify the evidence used for the manuscript, but a checkout on another commit may behave differently. When a claim affects correctness or operations, confirm it in the deployed binary's source, configuration schema, `--help` output, metrics, and tests.

## The shortest useful reading path

For a first pass through the implementation, begin with the root [`README.md`](../README.md), then read [`docs/separation-compute-storage.md`](../docs/separation-compute-storage.md) and [`docs/core_changes.md`](../docs/core_changes.md). The first establishes the system boundary; the second explains why an extension alone cannot make an upstream PostgreSQL process behave as a disposable Neon compute.

Next, trace one write and one read rather than attempting to read a component directory from top to bottom. For a write, follow [`pgxn/neon/walproposer.c`](../pgxn/neon/walproposer.c), [`safekeeper/src/timeline.rs`](../safekeeper/src/timeline.rs), the broker schema in [`storage_broker/proto/broker.proto`](../storage_broker/proto/broker.proto), and [`pageserver/src/walingest.rs`](../pageserver/src/walingest.rs). For a read, follow [`pgxn/neon/pagestore_smgr.c`](../pgxn/neon/pagestore_smgr.c), the request types in [`libs/pageserver_api/src/pagestream_api.rs`](../libs/pageserver_api/src/pagestream_api.rs), and [`pageserver/src/page_service.rs`](../pageserver/src/page_service.rs). Chapter 21 turns those files into a guided exercise.

Finally, read tests as executable architecture. [`test_runner/regress/test_normal_work.py`](../test_runner/regress/test_normal_work.py) is a compact end-to-end starting point. The fixtures in [`test_runner/fixtures/neon_fixtures.py`](../test_runner/fixtures/neon_fixtures.py) reveal the configuration and process topology hidden behind each test helper. Once a path is familiar, choose a failure-oriented test from the subject index below and observe which invariant it protects.

## PostgreSQL foundations

Neon preserves PostgreSQL's SQL executor, transactions, MVCC, buffer manager, page formats, and WAL machinery while changing important storage and durability integration points. The official [PostgreSQL internals overview](https://www.postgresql.org/docs/17/overview.html) is the broadest entry. Follow it with [database physical storage](https://www.postgresql.org/docs/17/storage.html), [page layout](https://www.postgresql.org/docs/17/storage-page-layout.html), and the [storage-manager interface](https://www.postgresql.org/docs/17/storage-file-layout.html). These are enough to make relation forks, block numbers, page headers, and `pd_lsn` concrete.

For concurrency, the official [MVCC chapter](https://www.postgresql.org/docs/17/mvcc.html) explains logical tuple visibility, while [routine vacuuming](https://www.postgresql.org/docs/17/routine-vacuuming.html) connects dead tuples, space reuse, visibility maps, planner statistics, and transaction-ID freezing. Keep that model separate from Neon's physical history of page versions by LSN. A row can have several MVCC tuple versions inside one reconstructed PostgreSQL page; the pageserver can also hold several historical physical states of that page.

For recovery, read the [WAL introduction](https://www.postgresql.org/docs/17/wal-intro.html), [WAL internals](https://www.postgresql.org/docs/17/wal-internals.html), [continuous archiving and PITR](https://www.postgresql.org/docs/17/continuous-archiving.html), and [warm standby](https://www.postgresql.org/docs/17/warm-standby.html). PostgreSQL's [streaming-replication protocol](https://www.postgresql.org/docs/17/protocol-replication.html) is useful because Neon deliberately reuses PostgreSQL-shaped connections for some nonstandard WAL and page-service exchanges.

The relevant source-code-fork delta is cataloged in [`docs/core_changes.md`](../docs/core_changes.md). The patched trees are pinned as [`vendor/postgres-v14`](../vendor/postgres-v14), [`vendor/postgres-v15`](../vendor/postgres-v15), [`vendor/postgres-v16`](../vendor/postgres-v16), and [`vendor/postgres-v17`](../vendor/postgres-v17). [`postgres.mk`](../postgres.mk) shows how those trees become versioned installations, while [`pgxn/Makefile`](../pgxn/Makefile), [`pgxn/neon/Makefile`](../pgxn/neon/Makefile), and [`pgxn/neon/README.md`](../pgxn/neon/README.md) separate the preloaded binary module from its SQL-visible extension objects. Prefer the newest supported fork when learning the current integration, then compare versions only when a compatibility branch in `pgxn/neon` requires it.

## Separation, durability, and consensus

The original storage argument begins in [`docs/rfcs/002-storage.md`](../docs/rfcs/002-storage.md). [`docs/rfcs/004-durability.md`](../docs/rfcs/004-durability.md) explains why foreground WAL durability and long-term pageserver durability are separate stages. Treat both as design history and reconcile their vocabulary with current safekeeper source.

For consensus theory, Leslie Lamport's [Paxos Made Simple](https://lamport.azurewebsites.net/pubs/paxos-simple.pdf) is the compact primary reference. It explains ballots, promises, accepted values, and quorum intersection. Neon is not a line-for-line implementation of the paper: its replicated object is a PostgreSQL WAL history, and the current protocol includes term histories and versioned membership. Use the paper to understand the proof shape, then use [`libs/safekeeper_api/src/models.rs`](../libs/safekeeper_api/src/models.rs), [`libs/safekeeper_api/src/membership.rs`](../libs/safekeeper_api/src/membership.rs), [`libs/walproposer`](../libs/walproposer), and [`safekeeper/src/timeline.rs`](../safekeeper/src/timeline.rs) for the actual model.

The best executable references are the inline unit tests in [`safekeeper/src/safekeeper.rs`](../safekeeper/src/safekeeper.rs), the simulation under [`safekeeper/tests/walproposer_sim`](../safekeeper/tests/walproposer_sim), [`test_runner/regress/test_wal_acceptor.py`](../test_runner/regress/test_wal_acceptor.py), and [`test_safekeeper_migration.py`](../test_runner/regress/test_safekeeper_migration.py). They make term changes, quorum loss, restart, divergent tails, and membership transitions more precise than a diagram can.

## Versioned pages and LSM-like storage

The foundational pageserver documents are [`docs/rfcs/002-storage.md`](../docs/rfcs/002-storage.md) and [`docs/rfcs/014-storage-lsm.md`](../docs/rfcs/014-storage-lsm.md). They introduce the key--LSN plane, image and delta layers, reconstruction, and compaction. They are conceptual references, not a promise that every current index or compaction algorithm has the data structure described there.

The classic external reference is O'Neil and colleagues' [Log-Structured Merge-Tree paper](https://dsf.berkeley.edu/cs286/papers/lsm-acta1996.pdf). It supplies the language of immutable runs, merge work, and amplification. Neon's pageserver is LSM-like rather than a generic ordered key-value LSM: it indexes a two-dimensional history, preserves branch points and PITR horizons, and can reconstruct a page by applying PostgreSQL WAL records to an older image.

For present behavior, start with [`pageserver/src/tenant/storage_layer.rs`](../pageserver/src/tenant/storage_layer.rs), [`pageserver/src/tenant/timeline/layer_manager.rs`](../pageserver/src/tenant/timeline/layer_manager.rs), and [`pageserver/src/tenant/layer_map.rs`](../pageserver/src/tenant/layer_map.rs). Ingestion is in [`pageserver/src/walingest.rs`](../pageserver/src/walingest.rs); reconstruction is centered in [`pageserver/src/tenant/timeline.rs`](../pageserver/src/tenant/timeline.rs); PostgreSQL-aware redo is coordinated by [`pageserver/src/walredo.rs`](../pageserver/src/walredo.rs). Flush, compaction, and GC behavior is exercised heavily by [`test_runner/regress/test_compaction.py`](../test_runner/regress/test_compaction.py), [`test_runner/regress/test_gc_aggressive.py`](../test_runner/regress/test_gc_aggressive.py), and [`test_runner/regress/test_pageserver_crash_consistency.py`](../test_runner/regress/test_pageserver_crash_consistency.py).

## Branches, PITR, and retention

Neon's public [PITR explanation](https://neon.com/blog/point-in-time-recovery-in-postgres) gives product-level intuition. The source-level mechanism is ancestry plus an LSN boundary: [`pageserver/src/tenant/metadata.rs`](../pageserver/src/tenant/metadata.rs) persists lineage, and ancestor-aware reads live in [`pageserver/src/tenant/timeline.rs`](../pageserver/src/tenant/timeline.rs). Timestamp-to-LSN mapping begins in [`pageserver/src/pgdatadir_mapping.rs`](../pageserver/src/pgdatadir_mapping.rs).

Cheap branch creation does not eliminate retention cost. [`test_runner/regress/test_branch_and_gc.py`](../test_runner/regress/test_branch_and_gc.py) and [`test_runner/regress/test_pitr_gc.py`](../test_runner/regress/test_pitr_gc.py) demonstrate why branch points and time horizons constrain GC. [`pageserver/src/tenant/timeline/detach_ancestor.rs`](../pageserver/src/tenant/timeline/detach_ancestor.rs) is the corresponding materialization path when an inherited dependency must eventually be severed.

## Object storage and crash consistency

Object stores provide durable blobs, not a multi-object database transaction. Neon makes an `IndexPart` the catalog of live layer objects, uploads referenced layers before the new index, and uses attachment generations to fence obsolete pageservers. The motivations are in [`docs/rfcs/025-generation-numbers.md`](../docs/rfcs/025-generation-numbers.md) and [`docs/rfcs/027-crash-consistent-layer-map-through-index-part.md`](../docs/rfcs/027-crash-consistent-layer-map-through-index-part.md).

Current publication and recovery behavior is in [`pageserver/src/tenant/remote_timeline_client.rs`](../pageserver/src/tenant/remote_timeline_client.rs), its [`index`](../pageserver/src/tenant/remote_timeline_client/index.rs) and [`upload`](../pageserver/src/tenant/remote_timeline_client/upload.rs) modules, and [`pageserver/src/tenant/upload_queue.rs`](../pageserver/src/tenant/upload_queue.rs). Generation-validated deletion and externally visible remote progress are in [`pageserver/src/deletion_queue.rs`](../pageserver/src/deletion_queue.rs). When evaluating another object-store backend, verify conditional-write, listing, retry, consistency, credential, and lifecycle assumptions rather than importing guarantees from one provider.

## Sharding and the control plane

Static storage sharding was proposed in [`docs/rfcs/031-sharding-static.md`](../docs/rfcs/031-sharding-static.md). The exact key mapping and shard identity types are now better learned from [`libs/pageserver_api/src/shard.rs`](../libs/pageserver_api/src/shard.rs) and [`libs/pageserver_api/src/key.rs`](../libs/pageserver_api/src/key.rs).

The storage controller's operational model is documented in [`docs/storage_controller.md`](../docs/storage_controller.md). Its durable intent and generation state live behind [`storage_controller/src/persistence.rs`](../storage_controller/src/persistence.rs); placement policy is in [`scheduler.rs`](../storage_controller/src/scheduler.rs); repeated convergence work is in [`reconciler.rs`](../storage_controller/src/reconciler.rs); and compute notification is in [`compute_hook.rs`](../storage_controller/src/compute_hook.rs). [`test_runner/regress/test_storage_controller.py`](../test_runner/regress/test_storage_controller.py) contains reconciliation cases, while [`test_sharding.py`](../test_runner/regress/test_sharding.py) is the next step after Chapter 14.

Do not use [`control_plane`](../control_plane) as evidence for Neon's hosted product orchestration. It is the developer-facing `neon_local` environment. The complete hosted provisioning, autosuspend policy, account system, and fleet scheduler are outside this repository. The public [Neon architecture overview](https://neon.com/docs/introduction/architecture-overview) describes the product boundary at a higher level; the repository remains the authority for the open-source components in this book.

## Compute, proxy, and protocols

The compute lifecycle begins in [`compute_tools/src/bin/compute_ctl.rs`](../compute_tools/src/bin/compute_ctl.rs) and [`compute_tools/src/compute.rs`](../compute_tools/src/compute.rs). The remote-storage hooks are under [`pgxn/neon`](../pgxn/neon), especially [`pagestore_smgr.c`](../pgxn/neon/pagestore_smgr.c), [`communicator.c`](../pgxn/neon/communicator.c), and [`file_cache.c`](../pgxn/neon/file_cache.c). The source comments in these files explain current cache and prefetch behavior more reliably than older diagrams.

For public PostgreSQL connections, begin with the official [frontend/backend protocol](https://www.postgresql.org/docs/17/protocol.html), [SCRAM authentication](https://www.postgresql.org/docs/17/sasl-authentication.html), and [libpq channel binding](https://www.postgresql.org/docs/17/libpq-connect.html#LIBPQ-CONNECT-CHANNEL-BINDING). Then trace Neon session setup through [`proxy/src/proxy/mod.rs`](../proxy/src/proxy/mod.rs), [`proxy/src/auth`](../proxy/src/auth), and [`proxy/src/compute`](../proxy/src/compute). Internal page messages are defined in [`libs/pageserver_api/src/pagestream_api.rs`](../libs/pageserver_api/src/pagestream_api.rs); the coexisting gRPC interface is in [`pageserver/page_api/proto/page_service.proto`](../pageserver/page_api/proto/page_service.proto).

Security configuration and known limitations are collected in [`docs/authentication.md`](../docs/authentication.md). Shared JWT claim types are in [`libs/utils/src/auth.rs`](../libs/utils/src/auth.rs). For the wider JWT threat model, read [RFC 8725](https://www.rfc-editor.org/rfc/rfc8725). Code support for a token, plaintext listener, or trust mode does not make that mode appropriate across a production trust boundary.

## Operations, self-hosting, and validation

The root [`README.md`](../README.md), [`Makefile`](../Makefile), and [`control_plane/README.md`](../control_plane/README.md) are the current build and local-cluster entry points. [`test_runner/README.md`](../test_runner/README.md) describes the Python integration harness. The container example's [`docker-compose/README.md`](../docker-compose/README.md) explicitly defines its narrower testing purpose; it should not be promoted into a production architecture by adding persistent volumes and assuming the missing control services no longer matter.

For self-hosting, use [`docs/storage_controller.md`](../docs/storage_controller.md), [`docs/authentication.md`](../docs/authentication.md), and each deployed binary's `--help` output together. Chapter 20 gives a deployment contract and startup order, but there is intentionally no upstream-supported one-command production manifest in this snapshot. A real deployment needs a durable controller database, a compute-notification integration, quorum placement, object storage, secrets and certificates, lifecycle automation, backups, monitoring, compatibility tests, and rehearsed failure recovery.

Observe the system through progress relationships rather than one health bit. Component metrics are declared near their implementations, while [`pageserver/src/metrics.rs`](../pageserver/src/metrics.rs), [`safekeeper/src/metrics.rs`](../safekeeper/src/metrics.rs), and controller metrics provide useful entry points. Fault-injection tests and failpoints are especially valuable because they expose the exact boundary between an acknowledged operation and the next durability stage.

## A chapter-to-evidence index

| Chapters | Primary repository evidence | External background |
| --- | --- | --- |
| 1--4 | `README.md`, separation docs, RFCs 002 and 004, shared ID/LSN types | PostgreSQL storage, WAL, and Neon architecture overview |
| 5--7 | `pgxn/neon`, `compute_tools`, `libs/walproposer`, `safekeeper` | PostgreSQL synchronous replication and Paxos |
| 8--10 | `pageserver/src/walingest.rs`, timeline/layer code, page service, pagestore hooks | PostgreSQL redo and the LSM paper |
| 11--13 | timeline metadata, GC/compaction, remote timeline client, deletion queue | PostgreSQL PITR and object-store provider semantics |
| 14--17 | storage controller, proxy, protocol models, authentication code, failure tests | PostgreSQL wire/authentication docs and JWT BCP |
| 18--20 | component metrics, test runner, local control plane, deployment docs | Your orchestrator, object store, PKI, and PostgreSQL HA manuals |
| 21--22 | source tree, tests, RFC index, current defaults in typed configuration | Distributed-storage and database-engine literature relevant to the question at hand |

This index is deliberately not a bibliography frozen in time. The durable learning habit is to connect every architectural noun to a current type, every safety claim to a state transition, every state transition to a test, and every deployment assumption to an observed failure exercise.

Return to the [Preface and chapter map](00-preface.md) or use the [Glossary](90-glossary.md) while reading the source.
