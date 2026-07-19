# 6. The Write Path

Harbor Bank's `transfer-742` has debited 25,000 cents from `acct-1001`, credited the same amount to `acct-2002`, and inserted a row in the `transfers` ledger, all inside one PostgreSQL transaction. PostgreSQL has changed tuple and index pages in `shared_buffers`. The application now issues `COMMIT` and waits for an answer.

On a traditional PostgreSQL server, it is tempting to picture commit as “save the changed pages.” That picture is already wrong: PostgreSQL commits by making write-ahead log durable, while dirty data pages can be written later. Neon preserves that principle and stretches it across machines. The changed relation pages are not copied synchronously to the pageserver. The WAL history is sent to safekeepers, and a quorum acknowledgment is what allows the compute to report a durable commit.

This is the most important sentence in Neon's write path:

> WAL crosses the durability boundary; page writes do not.

Everything else follows from it.

## From tuples to dirty buffers

When each `UPDATE` finds an account tuple, PostgreSQL performs its usual MVCC work. It creates a new tuple version according to PostgreSQL's heap rules, adjusts index pages if indexed values changed, assigns transaction and command identifiers, and marks affected buffers dirty. The `INSERT` does the same for a transfer-ledger heap page and its indexes.

At the same time, PostgreSQL constructs WAL records describing the changes. Each record receives a log sequence number, or LSN, denoting its position in the byte stream. A data page stores the LSN of the latest WAL record reflected in its contents. This gives PostgreSQL its WAL-before-data rule: a dirty page must not reach its persistent destination before WAL through that page LSN is safely flushed. Otherwise a crash could leave a page containing a change that recovery history does not contain.

For a deeper treatment of heap pages, tuple visibility, and WAL record types, see the PostgreSQL documentation linked at the end of this chapter. For our purpose, the key fact is that WAL describes a causally ordered history from which pages can be reconstructed.

Neon adds details needed when reconstruction can happen while the original transaction is still active. Its PostgreSQL source-code fork includes the command ID in relevant heap WAL records. Vanilla crash recovery can often substitute a harmless command ID because the originating transaction is no longer running. A pageserver may reconstruct a page and return it to another compute backend before that transaction ends, so the precise value can affect visibility. This change also means Neon WAL is not byte-for-byte compatible with unmodified PostgreSQL WAL.

## A dirty-buffer flush is not remote durability

The buffer manager may decide to evict or checkpoint a dirty buffer before or after the transaction commits. For a permanent relation it eventually calls Neon's smgr implementation in [`pgxn/neon/pagestore_smgr.c`](../pgxn/neon/pagestore_smgr.c). On PostgreSQL 17 this is normally `neon_writev`; older versions use `neon_write` one block at a time.

The function does not issue a `PutPage` request to a pageserver. Instead, it calls `neon_wallog_pagev` to verify that every page has a recoverable WAL representation, records the page's last-written LSN, and places the image in the Local File Cache. The LFC copy can accelerate a later read on this compute, but it is disposable. A cache error can disable the cache without invalidating the database.

This makes a page flush fundamentally different from a conventional file write:

```text
dirty shared buffer
       |
       +----> last-written-LSN metadata
       |
       +----> Local File Cache       (performance copy)

corresponding WAL
       |
       +----> local pg_wal           (ordered staging)
       |
       +----> safekeeper quorum      (commit durability)
       |
       +----> pageserver ingestion   (page reconstruction)
```

The `neon_writeback` smgr method is correspondingly a no-op. There is no local permanent relation file for the kernel to push to stable storage, and its source contains a TODO acknowledging that ordinary smgr writeback semantics do not map directly to this design.

Neon is strict about the premise that WAL can reproduce the page. Free-space-map and visibility-map changes are not always logged with enough detail by stock PostgreSQL, so Neon forces appropriate logging. It recognizes legitimate zero-filled extension pages and empty heap pages. If a primary attempts to flush an unexplained non-WAL-logged permanent page, the extension panics rather than silently create state that the pageserver can never reconstruct.

Index builds illustrate why this is subtle. Some PostgreSQL index access methods build pages through the buffer manager without logging each change, then WAL-log the finished index as full-page images. An evicted intermediate page would be lost in Neon. Patched-core calls such as `smgr_start_unlogged_build`, `smgr_finish_unlogged_build_phase_1`, and `smgr_end_unlogged_build` explicitly bracket the operation. During the unlogged phase, those nominally permanent pages use local md storage; after a complete WAL representation exists, the relation rejoins the remote path.

Temporary and unlogged relations take the simpler local branch throughout. Their writes call PostgreSQL's `md.c` methods, because their semantics allow or require compute-local storage.

## Local WAL is the first ordering boundary

The transaction's WAL begins in PostgreSQL memory and then reaches files under local `pg_wal`. Although the compute's disk is ephemeral, this local flush is not skipped. [`pgxn/neon/walproposer_pg.c`](../pgxn/neon/walproposer_pg.c) only broadcasts through PostgreSQL's local flush pointer. The local WAL machinery therefore preserves PostgreSQL's ordering rules and gives the walproposer a stable byte sequence to stream while the process is alive.

At startup, `pg_init_walproposer` registers a background worker that begins after recovery finishes. `WalProposerMain` initializes itself as a pseudo-walsender and maintains a physical replication slot named `wal_proposer_slot`. PostgreSQL wakes the proposer as new WAL becomes flushable. The proposer sends that WAL to the endpoint's safekeepers and processes their acknowledgments.

The slot prevents needed WAL from being discarded too early. If a segment is no longer available locally, Neon's on-demand WAL reader can fetch it from the elected safekeeper donor. This matters for a replaceable compute: a local WAL directory is a working set, not the complete historical archive.

## Quorum is the commit boundary

The endpoint has three safekeepers: A in `az-a`, B in `az-b`, and C in `az-c`. The walproposer establishes a leader term, agrees on the common log history, and streams the transfer's records. Each safekeeper persists received WAL and reports its progress. When two of the three have acknowledged a position containing the commit record, that position is acknowledged by a quorum.

The implementation in [`pgxn/neon/walproposer.c`](../pgxn/neon/walproposer.c) computes the quorum order statistic rather than trusting the fastest node. It will not commit an entry inherited only from an older term until the current term has established its own log position. It also supports membership generations and joint configurations so a safekeeper set can be changed without briefly pretending that two unrelated majorities are the same quorum. Chapter 7 develops that consensus machinery in detail.

After the quorum commit LSN advances, `walprop_pg_process_safekeeper_feedback` presents it to PostgreSQL through the normal standby-reply machinery as a synchronous-replication flush position. PostgreSQL can then release the backend waiting in synchronous commit. Harbor Bank receives `COMMIT` success for `transfer-742`.

The ordering is therefore:

```text
backend        PostgreSQL WAL       walproposer        safekeepers
   |                 |                   |                  |
   |-- COMMIT ------>|                   |                  |
   |                 |-- local flush --->|                  |
   |                 |                   |-- WAL ---------->|
   |                 |                   |<-- persisted ----| quorum
   |                 |<-- flush reply ---|                  |
   |<-- success -----|                   |                  |
```

The success does **not** wait for the pageserver to ingest the WAL, build a persistent layer, upload that layer to object storage, or receive either account page as a separate object. Those operations may lag behind the transaction while safekeepers retain the recent WAL.

This division is deliberate. Safekeepers are optimized for small, ordered, synchronous WAL appends; pageservers are optimized for versioned page reconstruction, compaction, and durable layer storage. Asking every transaction to wait for layer creation and object-store latency would place the slower archival path in the commit critical path.

## How the pageserver eventually sees the write

The pageserver connects to safekeepers using PostgreSQL physical-replication framing. In the current path, safekeepers can send interpreted WAL batches through that stream; the pageserver WAL receiver validates their order, and WAL ingest translates record effects into key/value versions and layer data. When a future request asks for an account page at or after this transaction's LSN, the pageserver starts from an older image and replays the relevant WAL records, or uses a newer materialized image produced by compaction.

This gives the same logical mutation two different progress markers. The safekeeper commit LSN answers, “Through which point has a quorum durably accepted the log?” Pageserver feedback includes positions such as last received, disk consistent, and remote consistent, answering how far reconstruction and longer-term storage have progressed.

Those markers must not be conflated. Immediately after Harbor Bank receives success, the commit is durable even if the pageserver has not processed it. If an account page remains in `shared_buffers` or LFC, the compute can read its local copy. If the compute and active pageserver disappear with `az-a` before pageserver catch-up, a later remote read on the replacement waits until the new attachment has ingested enough WAL. Chapter 10 follows precisely that cold-read case.

## Backpressure keeps the gap finite

Allowing pageserver work to lag improves commit latency, but unbounded lag would fill safekeeper disks, delay cold reads, and increase recovery work. Safekeepers therefore return pageserver feedback to the walproposer. The proposer aggregates the slowest relevant positions across page shards and exposes lag to the compute.

Neon installs a callback into PostgreSQL's interrupt-processing path. Writer backends periodically run this callback at normal `CHECK_FOR_INTERRUPTS` sites. If received, disk-consistent, or remote-consistent WAL falls too far behind configured thresholds, the callback sleeps the writer. This is rate control rather than a change to the commit rule: individual commits still become durable at safekeeper quorum, but sustained write throughput is reduced until downstream storage catches up.

This placement matters. Applying backpressure only inside the walproposer would allow SQL backends to keep generating WAL and consume local resources. Applying it to every statement regardless of lag would penalize normal traffic. The interrupt hook distributes the delay among the backends creating pressure and remains responsive to cancellation and shutdown.

Sharding adds another conservative choice. A relation page maps to one pageserver shard, but WAL can affect keys on several shards. Backpressure uses the minimum progress across relevant shards, because the endpoint is only as caught up as its slowest storage participant.

## Failure windows, one by one

The write path is easiest to trust when we examine where the compute might vanish.

If it dies before generating a commit record, ordinary PostgreSQL recovery semantics treat the transaction as uncommitted. Dirty page copies in memory or LFC are irrelevant.

If it dies after local WAL flush but before quorum acceptance, the client has not received commit success. Some safekeepers may have a suffix that the next election truncates, or the record may later prove to be present on a valid majority. Consensus, not the lost local disk, decides the authoritative history.

If it dies after quorum acceptance but before replying to the client, the transaction is durable, although the client sees an ambiguous outcome—the standard distributed-systems ambiguity of a lost commit response. Harbor Bank cannot safely infer “not committed” from a broken socket. It needs a unique idempotency key such as `transfer-742` and a transaction-status lookup or retry protocol that turns repeated requests into one business operation. Neon preserves the committed database history; it does not provide application-level exactly-once transfer semantics.

At 11:07 `ledger-primary` dies after replying, and all of `az-a` also removes safekeeper A and the attached pageserver. Safekeepers B and C retain a quorum containing the commit. Storage attaches to a pageserver in `az-b` or `az-c`, reloads remote layers, and replays the retained interval. External orchestration starts replacement compute at the authoritative LSN, after which the proxy reroutes reconnecting clients. The discarded LFC page is not part of recovery, and the service restoration interval is not zero.

If the event is a network partition, the old `ledger-primary` may still believe it is healthy. The replacement must establish a newer term so the surviving safekeepers reject the stale proposer when connectivity returns. The storage controller similarly assigns a newer attachment generation to fence the old pageserver's remote-storage authority. Starting replacements without those fences would trade downtime for split brain.

If a safekeeper fails, the remaining quorum can continue according to membership rules. If a pageserver is behind, safekeepers retain WAL and reads may wait; feedback eventually throttles additional writes. If object storage is temporarily slow, remote-consistent progress lags and backpressure can engage without redefining already acknowledged commits.

The result is not that failures become free. The architecture makes the durability claim precise: after successful synchronous commit, the authoritative ordered WAL exists on a safekeeper quorum. Page availability and archival progress are separate, observable stages.

## Returning to Harbor Bank

At the end of `transfer-742`, no permanent `accounts` or `transfers` relation file needs to have been fsynced on the compute. The dirty buffers may still be present, and copies may have entered LFC. What justifies the success response is the commit record's quorum position.

Later, pageservers transform that history into reconstructible page versions. Much later, compaction may combine image and delta layers, and garbage collection may remove versions that no branch or lease still needs. The write path has therefore produced more than a changed page: it has appended an immutable point to a timeline from which many page views can be derived.

That is also the foundation for branching and point-in-time recovery. They are not copies made during this transaction; they are alternative ways of retaining and reading the WAL-defined history.

## Further reading

The PostgreSQL documentation provides broader treatments of [write-ahead logging](https://www.postgresql.org/docs/17/wal-intro.html), [asynchronous versus synchronous commit](https://www.postgresql.org/docs/17/wal-async-commit.html), and [streaming replication](https://www.postgresql.org/docs/17/warm-standby.html#STREAMING-REPLICATION). Neon changes the placement of the participants, not the fundamental reason WAL must precede data.

## Source trail

Permanent-page flush behavior is implemented by `neon_write`, `neon_writev`, and `neon_wallog_pagev` in [`pgxn/neon/pagestore_smgr.c`](../pgxn/neon/pagestore_smgr.c). PostgreSQL integration and synchronous-replication feedback live in [`pgxn/neon/walproposer_pg.c`](../pgxn/neon/walproposer_pg.c); election and quorum calculations are in [`pgxn/neon/walproposer.c`](../pgxn/neon/walproposer.c). Current pageserver WAL reception begins in [`pageserver/src/tenant/timeline/walreceiver/walreceiver_connection.rs`](../pageserver/src/tenant/timeline/walreceiver/walreceiver_connection.rs), with ingestion in [`pageserver/src/walingest.rs`](../pageserver/src/walingest.rs). End-to-end failure cases are exercised in [`test_runner/regress/test_wal_acceptor.py`](../test_runner/regress/test_wal_acceptor.py).

Next: [Chapter 7 — Safekeepers and Consensus](07-safekeepers-and-consensus.md).
