# 5. The Stateless Compute

Return to Harbor Bank during its business-hour peak. The service sends this simplified transaction to `ledger-primary`:

```sql
BEGIN;
UPDATE accounts SET balance_cents = balance_cents - 25000
WHERE account_id = 'acct-1001';
UPDATE accounts SET balance_cents = balance_cents + 25000
WHERE account_id = 'acct-2002';
INSERT INTO transfers(id, debit_account_id, credit_account_id, amount_cents)
VALUES ('transfer-742', 'acct-1001', 'acct-2002', 25000);
COMMIT;
```

Nothing in this SQL looks unusual. PostgreSQL still parses and plans the statements, takes row and relation locks, checks visibility through MVCC, modifies 8 KiB pages in `shared_buffers`, and generates write-ahead log records. An application can use the PostgreSQL wire protocol and familiar drivers without knowing where those pages ultimately live. The abbreviated example is not a complete banking design: Harbor Bank remains responsible for authorization, constraints, accounting rules, affected-row checks, and idempotent retry behavior.

The unusual part begins below the buffer manager. In a conventional PostgreSQL installation, a buffer miss eventually becomes a read from a relation file under `PGDATA`, and a dirty buffer is eventually written back to that file. The server owns both the database engine and its durable files. A Neon compute keeps the database engine but gives up ownership of the durable relation files. Permanent relation pages are fetched from a pageserver, while changes become durable through WAL sent to safekeepers.

This separation is the central move in Neon. It makes compute replaceable, but “stateless compute” is a deliberately compressed phrase. A compute has plenty of state while it is running. The accurate statement is narrower:

> A compute node is not the durable owner of permanent PostgreSQL relation pages, and it can reconstruct the local state needed to resume at a known WAL position.

That distinction will prevent several misconceptions as we follow the transaction through the rest of the book.

## PostgreSQL is still the database engine

Neon does not replace PostgreSQL's parser, planner, executor, type system, lock manager, transaction manager, or buffer manager. The compute node is a patched PostgreSQL distribution with a shared-preload extension in [`pgxn/neon`](../pgxn/neon). Most SQL behavior therefore remains PostgreSQL behavior.

At postmaster startup, `_PG_init` in [`pgxn/neon/neon.c`](../pgxn/neon/neon.c) assembles the Neon-specific parts of the process. It initializes the remote page-store client, relation-size cache, Local File Cache, WAL proposer, last-written-LSN cache, prefetch communicator, extension download support, DDL hooks, and logical-replication monitoring. It also installs callbacks needed for on-demand WAL reads and read-replica startup.

The most consequential hook is at PostgreSQL's storage-manager, or `smgr`, boundary. Internally, PostgreSQL identifies a relation by tablespace, database, and relation identifiers. Each relation has forks—for example, the main data fork, free-space map, visibility map, and initialization fork—and each fork is an array of fixed-size blocks. Higher layers ask smgr to create a relation, find its size, read blocks, extend it, truncate it, or write blocks. They do not need to know whether the implementation uses local files.

`pg_init_libpagestore` in [`pgxn/neon/libpagestore.c`](../pgxn/neon/libpagestore.c) installs Neon's smgr and database-size hooks when a pageserver connection is configured. [`pgxn/neon/pagestore_smgr.c`](../pgxn/neon/pagestore_smgr.c) supplies the `neon_smgr` method table. On PostgreSQL 17, for example, its `smgr_readv` and `smgr_writev` methods point to Neon's vectorized read and write implementations.

This creates a clean dividing line:

```text
SQL, MVCC, locks, executor
            |
      shared_buffers
            |
    PostgreSQL smgr API
       /           \
permanent           temporary and unlogged
relations            relations
   |                      |
Neon page/WAL path     local md.c files
```

Permanent relations use Neon storage. Temporary relations remain local because PostgreSQL defines them as session-local. Unlogged relations also use local files and are lost when the compute restarts, which is consistent with PostgreSQL's promise that unlogged data does not survive a crash. A few index-building algorithms temporarily create pages without normal per-page WAL records; Neon and its PostgreSQL source-code fork explicitly mark those build phases so the pages can remain local until a full WAL representation exists.

## What “stateless” does and does not remove

It helps to divide compute-local state into three groups.

The first group is disposable performance state. `shared_buffers` contains recently used pages. Each compute may also have a Local File Cache, or LFC, holding page images outside shared buffers. Backend processes maintain page-server connections and prefetch queues. None of these copies is authoritative. Losing them makes later reads slower, not incorrect.

The second group is local state with intentionally local semantics. Temporary tables, unlogged relations, temporary sort files, process memory, sockets, and backend sessions disappear with the compute. An application that chooses an unlogged table has already accepted that durability boundary. Active sessions and in-flight transactions likewise cannot migrate through a process failure.

The third group is PostgreSQL scaffolding that must exist locally even though it need not be preserved on the compute's disk. PostgreSQL expects a data directory containing `pg_control`, configuration, directory structure, transaction-status files, and a usable WAL segment. Neon creates a slim basebackup containing that material at startup. Despite the name, it is not `pg_basebackup` and normally does not contain all relation files. The pageserver can supply relation blocks later, on demand.

The local `pg_wal` directory also deserves care. PostgreSQL first writes WAL through its ordinary machinery, and the walproposer broadcasts WAL only through the locally flushed position. Local WAL is therefore real operational state and enforces ordering inside a running compute. It is not, however, the long-term durability authority: safekeeper quorum is the transaction durability boundary, and a new compute can recover missing WAL from safekeepers.

This is why it is misleading to imagine a compute as a pure function with no disk. It is closer to a replaceable execution environment whose durable inputs live elsewhere.

## Why PostgreSQL needs patches

An extension handles much of the integration, but upstream PostgreSQL was not designed around a remote, versioned block store. [`docs/core_changes.md`](../docs/core_changes.md) inventories the remaining source-code changes, and Neon's PostgreSQL 17 fork is pinned under [`vendor/postgres-v17`](../vendor/postgres-v17).

Some patches expose extension points. Neon needs to replace smgr operations and route functions such as database-size calculation through storage abstractions rather than direct filesystem scans. PostgreSQL also passes relation persistence into smgr so Neon can distinguish permanent, temporary, and unlogged data.

Some patches protect correctness. Neon tracks the LSN at which each evicted page was last written. That knowledge lets a later page request ask for a version that is new enough without forcing the pageserver to wait for unrelated recent WAL. Heap WAL records carry command IDs because Neon may reconstruct a page while the transaction that modified it is still running; vanilla recovery can normally ignore that detail because it replays after the original transaction is gone. Sequence updates are logged more aggressively so a discarded page cannot make a sequence appear to move backward.

Other patches address latency. A local kernel can read ahead adjacent disk blocks cheaply. A remote page request has network latency, so waiting for one block before asking for the next would make scans painfully serial. Neon adds prefetch opportunities to PostgreSQL access paths and batches reads where the PostgreSQL version permits it.

Finally, startup itself is different. A normal PostgreSQL restart locates a checkpoint record in local WAL and replays forward. A Neon basebackup contains a `neon.signal` file naming an LSN at which the generated state is already consistent. Neon's PostgreSQL source-code fork can start from that point without finding a conventional checkpoint record in the bootstrap WAL segment.

These changes are not incidental optimizations. Together they adapt PostgreSQL's assumptions from “the durable file is beside me” to “the durable history is remote, versioned by LSN, and reconstructible.”

## Three kinds of compute

The compute API models a node as a primary, replica, or static compute. A primary accepts writes and runs the walproposer. A replica follows WAL from safekeepers and serves pages at its replay position. A static compute is pinned to a chosen LSN, useful for historical reads or operations that need a fixed view.

All three use the same remote page abstraction, but their notion of “the right page” differs. A primary normally wants the newest version. A replica must not see beyond its replay LSN, even if a newer version already exists on the pageserver. A static compute must keep its chosen historical LSN protected from garbage collection. This is one reason page identity alone is insufficient in Neon: every meaningful remote read is conceptually a request for **page P at LSN L**.

## Compute still participates in consistency

Separating storage does not turn compute into an untrusted cache that can ignore ordering. The compute remains responsible for several invariants.

It must generate correct PostgreSQL WAL for every durable mutation. It must obey WAL-before-data, ensuring that a page image is never treated as recoverable at an LSN whose WAL has not been flushed. It must tell the pageserver a conservative last-modified position when requesting a page. It must wait for safekeeper quorum before acknowledging a synchronous commit. On replicas it must coordinate page reads with WAL replay so one query cannot assemble an impossible mixture of versions.

Return to `transfer-742`. While it runs, the two account pages, transfer-ledger pages, and relevant index pages may exist only as dirty buffers in compute memory, with corresponding WAL in PostgreSQL's WAL buffers and local WAL files. At commit, the decisive artifact is the WAL commit record. If a quorum of safekeepers acknowledges that history and the compute immediately disappears, a replacement does not need the old compute's page files. It can start at an elected LSN and retrieve reconstructed account and transfer pages later. If the compute dies before quorum confirmation, the client did not receive a successful commit and the uncommitted branch of history need not become authoritative.

This is exactly the 11:07 failure. The `ledger-primary` incarnation in `az-a` vanishes with its caches and local files while safekeepers in `az-b` and `az-c` preserve quorum. A pageserver attachment and replacement compute in a surviving zone can reconstruct durable history. That process has a nonzero RTO: “replaceable” means the machine is not the sole durable copy, not that sessions, in-flight queries, and warm caches teleport instantaneously.

This makes compute elasticity possible because lifetime and durability are no longer the same axis. A compute can grow, shrink, stop, or move without copying an entire database image. The trade is that a buffer miss may now cross a network and that correctness depends on explicit LSN contracts among compute, safekeepers, and pageservers.

The next two chapters follow both sides of that trade. First we will watch the bank transfer become durable without writing a permanent local relation file. Later, in Chapter 10, we will clear the replacement compute's caches and watch PostgreSQL retrieve the same page at the correct point in history.

## Further reading

For PostgreSQL background, the official documentation gives compact introductions to [database page layout](https://www.postgresql.org/docs/17/storage-page-layout.html) and [write-ahead logging](https://www.postgresql.org/docs/17/wal-intro.html). Those concepts are assumed rather than rederived in full here.

## Source trail

The primary code paths for this chapter are `_PG_init` in [`pgxn/neon/neon.c`](../pgxn/neon/neon.c), `pg_init_libpagestore` in [`pgxn/neon/libpagestore.c`](../pgxn/neon/libpagestore.c), and the `neon_smgr` table in [`pgxn/neon/pagestore_smgr.c`](../pgxn/neon/pagestore_smgr.c). In the pinned PostgreSQL 17 fork, [`src/include/storage/smgr.h`](../vendor/postgres-v17/src/include/storage/smgr.h) exposes the hooks, relpersistence argument, and unlogged-build phases; [`src/include/access/neon_xlog.h`](../vendor/postgres-v17/src/include/access/neon_xlog.h) defines the command-ID-bearing records; and [`src/backend/commands/sequence.c`](../vendor/postgres-v17/src/backend/commands/sequence.c) shows `SEQ_LOG_VALS` set to zero. The broader patch inventory is [`docs/core_changes.md`](../docs/core_changes.md), while compute modes are defined in [`libs/compute_api/src/spec.rs`](../libs/compute_api/src/spec.rs).

Next: [Chapter 6 — The Write Path](06-the-write-path.md).
