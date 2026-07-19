# 8. From WAL to Versioned Pages

At the end of the previous chapter, Harbor Bank's `transfer-742` was durable because the safekeepers in `az-b` and `az-c` formed a quorum that had flushed its commit WAL. Yet the Pageserver might not have processed that WAL, and no object-store layer need contain the changed account and transfer-ledger pages. This is not a contradiction. Neon deliberately divides the fast act of committing a log from the heavier act of turning that log into queryable, long-lived page history.

The Pageserver performs that second act. It consumes committed WAL, interprets each record as changes to Neon keys, and appends versions stamped with log sequence numbers. The result is no longer a conventional PostgreSQL data directory. It is a temporal key-value history that can answer a question PostgreSQL's storage manager normally never asks: “What was this page at this LSN?”

## Following a safekeeper

Each active Pageserver timeline has one active WAL streaming connection. The receiver manager in [`walreceiver.rs`](../pageserver/src/tenant/timeline/walreceiver.rs) does not hard-code one safekeeper forever. Its connection manager subscribes to broker updates, considers which safekeepers are available and how far each has progressed, and can switch when the current source is stale or lagging. The selection logic and its edge-case tests live in [`walreceiver/connection_manager.rs`](../pageserver/src/tenant/timeline/walreceiver/connection_manager.rs).

When a connection begins, [`handle_walreceiver_connection`](../pageserver/src/tenant/timeline/walreceiver/walreceiver_connection.rs) reads the timeline's last complete record LSN, skips any required WAL padding or page header, normalizes the position, and starts physical replication there. Restarting from a complete record boundary matters. An LSN denotes a byte position, but the middle of a WAL record is not a meaningful ingest boundary.

The current ingest connection uses the **interpreted** protocol. A received `InterpretedWalRecords` batch contains records already decoded into a version-neutral representation, plus positions describing the source WAL range. The old Vanilla receiver path now returns an error for ingestion. This is a useful example of why architecture prose must be checked against executable code: saying that the Pageserver always receives a raw byte stream and performs every decoding step locally is no longer accurate.

Optional contiguity validation compares the raw-WAL start of a batch with the expected position. A forward gap marks the timeline as critical because silently skipping bytes could omit a database change. Receiving an overlapping range can be legitimate in a sharded system, where another shard's stream position trails this shard, but repeated record positions are still checked. Corruption detection is included in feedback to the safekeeper rather than hidden as a local read anomaly.

## From PostgreSQL objects to Neon keys

PostgreSQL identifies a relation page by tablespace, database, relation, fork, and block number. Its durable state also includes more than relation blocks: relation-size metadata, transaction-status structures, multixact state, two-phase files, replication metadata, and other auxiliary data all influence recovery and subsequent database behavior.

Neon maps these objects into an ordered keyspace. Relation blocks become data keys; directories, sizes, and auxiliary structures have metadata keys. The mapping code is concentrated in [`pgdatadir_mapping.rs`](../pageserver/src/pgdatadir_mapping.rs), while [`walingest.rs`](../pageserver/src/walingest.rs) translates interpreted records into operations on those keys.

Consider the heap page containing the `acct-1001` tuple. An update WAL record may not contain a ready-made final 8 KiB page. It often says, in PostgreSQL-specific terms, how to transform a previous page. Neon can store that record as a delta value for the page key. Some records contain a full-page image, and some operations initialize a new page without requiring an older version. Those can be stored as image-like values. If one WAL record modifies several pages, `WalIngest` associates an appropriate value with every affected key. This duplication is intentional: later page reconstruction should find the relevant history by page key without scanning the entire global WAL stream.

The transfer also changes metadata. An inserted transfer tuple may extend a relation; a commit changes transaction status. `WalIngest::ingest_record` updates its checkpoint-derived state and emits the corresponding data and metadata operations. Shard filtering may discard values whose keys belong elsewhere, but every shard still advances its record position. Otherwise shards with no keys in a batch would appear permanently behind the same global WAL history.

The transformation can be summarized as follows:

```text
PostgreSQL WAL history

  LSN L1: debit account page delta -----> key K_debit_page   @ L1
  LSN L2: credit account page delta ----> key K_credit_page  @ L2
  LSN L3: transfer ledger page delta ---> key K_transfer     @ L3
  LSN L4: transaction commit -----------> key K_clog         @ L4

Neon history is grouped by key, while LSN preserves the original order.
```

The labels are illustrative; one SQL statement can generate many WAL records, and one record can touch multiple keys. Neon does not invent a one-record-per-statement correspondence.

## Publishing an ingest batch atomically

The receiver does not write every decoded field directly into a globally visible map. It starts a [`DatadirModification`](../pageserver/src/pgdatadir_mapping.rs), which buffers data values, metadata values, range deletions, relation-size changes, and the record LSNs being processed. Values for a particular key remain in LSN order.

This staging object matters for correctness. Suppose a WAL record both initializes a relation page and updates the relation's recorded size. If `last_record_lsn` advanced after the first change but before the second, a concurrent page-service request could believe the record was fully available while observing only half its effects. `DatadirModification::commit` first writes the pending batches and deletions through the timeline writer, then calls `finish_write` for the completed record positions. Publication follows data installation.

The receiver can group several records into one modification for throughput. It commits after a configured record count, before a record that demands flushing prior uncommitted records, or when pending payload exceeds 8 MiB. Grouping does not turn those records into one PostgreSQL transaction, nor does it define SQL visibility. PostgreSQL's transaction-status data and MVCC rules still decide whether a tuple is visible. The Pageserver boundary only guarantees that it never advertises a record position whose stored effects are incomplete.

After publication, the newest values live in the timeline's open ephemeral layer. The next chapter explains that structure. For now, the significant point is that ingest has converted an ordered log into an indexed set of `(key, LSN) -> value` versions without losing record ordering.

## Four LSNs, four claims

An LSN by itself is only a position. The component and adjective attached to it tell us which safety claim has been established. The [`Timeline`](../pageserver/src/tenant/timeline.rs) structure makes the distinctions explicit.

| Position | Established fact | What it does **not** yet imply |
|---|---|---|
| Safekeeper `commit_lsn` | A quorum accepted the canonical WAL and this safekeeper has it locally available. | The Pageserver can already reconstruct every affected page. |
| Pageserver `last_record_lsn` | All effects through this complete WAL record have been ingested and published. | Those effects survive loss of the Pageserver's local disk. |
| Pageserver `disk_consistent_lsn` | History through this point has been flushed into locally durable layer files and metadata. | The active object-store index exposes it. |
| Visible `remote_consistent_lsn` | Required remote layers and index state are uploaded, and the active attachment generation has been validated. | Every old copy may immediately be deleted; other retention rules still apply. |

These positions normally move in that order but at different rates. For example, immediately after `transfer-742` commits, safekeepers may be at `L4`, Pageserver ingest at `L2`, local layer durability at `L0`, and visible remote durability earlier still. That state is healthy for a short interval.

`last_record_lsn` is a `SeqWait` value containing both the end of the last processed record and the previous record's starting position. [`Timeline::finish_write`](../pageserver/src/tenant/timeline.rs) advances it after values are installed. A page request for a newer LSN calls `Timeline::wait_lsn`; the Pageserver waits for ingestion rather than returning a stale page and pretending it satisfies the request.

`disk_consistent_lsn` advances only in the flush path and is monotonic at runtime. After a crash, WAL processing can resume from this durable boundary. Files beyond it might happen to exist, but the recovery contract does not require them to be complete or mutually consistent.

Remote consistency has a projected and a visible form. Projected means this Pageserver's upload queue has completed the corresponding index update in its generation. Visible additionally means generation validation has made the value safe to advertise outside the attachment. Chapter 13 explains why this extra fence is necessary before safekeepers remove WAL.

## What happens on an immediate page read?

Suppose Harbor Bank commits `transfer-742`, then `az-a` removes the compute and attached Pageserver before ingestion reaches the commit. After the storage controller attaches the shard to a Pageserver in `az-b` or `az-c`, the next balance `SELECT` asks for the account page at a recent LSN. The replacement Pageserver sees that the request lies beyond `last_record_lsn` and waits. As committed WAL arrives from a surviving safekeeper, the receiver installs all effects and advances the waiter. Only then does reconstruction proceed.

This wait is why asynchronous ingestion does not weaken consistency. It affects latency when the compute outruns the Pageserver, not the requested version. Safekeeper and Pageserver feedback allows the system to measure this gap, and separate backpressure settings can slow writers if received, locally durable, or remotely durable progress falls too far behind.

If the Pageserver disappears before flushing the bank transaction, the open ephemeral state disappears. Its published metadata still identifies an earlier safe point. On reattachment, the receiver requests WAL from that point and repeats ingestion. `WalIngest` is therefore part of a replayable materialization pipeline, not a second source of truth. A newer attachment generation also prevents the `az-a` Pageserver from resuming as remote-storage owner if the outage was only a partition.

If it crashes after local flush but before the relevant remote index update, local files may be reusable, yet long-term authority still comes from the remote publication protocol. The layers are immutable, making duplicate creation or upload manageable. A repeated materialization can waste work; it must not invent a different page history for the same WAL.

## The temporal-database insight

At the safekeeper boundary, WAL is still a mostly global sequence optimized for append and recovery. At the Pageserver ingest boundary, it becomes history organized by logical object. Each page key can have a base image and a sequence of deltas at different LSNs. Metadata is versioned in the same space. This arrangement is what makes an old page read and a cheap branch possible.

It also shifts work. Writes avoid synchronously rewriting remote pages, but reads sometimes reconstruct a page from several values. Maintenance later compacts those values and creates new images to control read amplification. Garbage collection removes versions that no branch, PITR policy, lease, or replica can still request. The next chapters follow those consequences.

For `transfer-742`, the important transition is complete: the durable fact “these WAL records were committed” has become a set of page and metadata versions that the Pageserver can search by key and LSN. No conventional full `PGDATA` copy was produced, and none was needed.

## Source trail

- [`pageserver/src/tenant/timeline/walreceiver.rs`](../pageserver/src/tenant/timeline/walreceiver.rs) and [`walreceiver/connection_manager.rs`](../pageserver/src/tenant/timeline/walreceiver/connection_manager.rs) manage the single active stream and source selection.
- [`walreceiver/walreceiver_connection.rs`](../pageserver/src/tenant/timeline/walreceiver/walreceiver_connection.rs) implements interpreted-batch receipt, contiguity checks, batching, and feedback.
- [`pageserver/src/walingest.rs`](../pageserver/src/walingest.rs) translates interpreted records into versioned repository operations.
- [`pageserver/src/pgdatadir_mapping.rs`](../pageserver/src/pgdatadir_mapping.rs) defines keys and `DatadirModification` publication.
- [`pageserver/src/tenant/timeline.rs`](../pageserver/src/tenant/timeline.rs) defines the ingest, disk, and remote-consistency watermarks.
- [`test_runner/regress/test_wal_receiver.py`](../test_runner/regress/test_wal_receiver.py) exercises source selection, catch-up, and failover.

Next: [Chapter 9, “The Pageserver Storage Engine.”](09-pageserver-storage-engine.md)
