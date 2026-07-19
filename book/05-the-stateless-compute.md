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

### Which PostgreSQL binary actually runs?

The direct answer is that Neon does **not** run an unmodified server binary from the public PostgreSQL packages. It maintains downstream PostgreSQL source trees for every supported major version. In this checkout, [`vendor/postgres-v14`](../vendor/postgres-v14), [`vendor/postgres-v15`](../vendor/postgres-v15), [`vendor/postgres-v16`](../vendor/postgres-v16), and [`vendor/postgres-v17`](../vendor/postgres-v17) are Git submodules pointing at branches of Neon's PostgreSQL fork. The top-level build configures and installs those trees under `pg_install/v14` through `pg_install/v17`, embedding the exact source revision in PostgreSQL's extra version string.

Calling this a Neon PostgreSQL **distribution** does not mean Neon wrote a second SQL database and copied PostgreSQL's interface. The great majority of the executable remains upstream PostgreSQL. Neon periodically incorporates upstream fixes and minor releases into its maintained branches, then carries a bounded patch set needed by remote storage and page-at-LSN recovery. The result still speaks the PostgreSQL client protocol and still uses PostgreSQL's catalogs, query engine, MVCC, locks, types, and extension framework. A normal matching `psql` client or driver can connect to it. The server binary itself is not interchangeable with a stock package, however: a stock server lacks Neon's startup, storage, WAL, and recovery contracts, and some Neon WAL records deliberately extend the upstream format.

This distinction matters operationally. Installing `postgresql-17` from an operating-system repository can provide client tools, but substituting its `postgres` executable for Neon's built `pg_install/v17/bin/postgres` does not produce a Neon compute. Conversely, the custom server binary alone does not produce elasticity or high availability. It must be loaded with the Neon integration library, configured for the correct timeline and storage endpoints, and joined to pageservers, a safekeeper quorum, and the external lifecycle and routing machinery described later.

### Four mechanisms cooperate

It is tempting to ask whether Neon is “a fork,” “an extension,” or “a shim.” The accurate answer is that it uses several mechanisms at different boundaries:

```text
application and PostgreSQL client protocol
                    |
        mostly upstream PostgreSQL engine
     parser | planner | executor | MVCC | locks
                    |
       Neon-patched PostgreSQL core
  hooks, startup rules, WAL details, redo support
                    |
   shared-preloaded neon.so integration library
 remote smgr | LFC | page protocol | walproposer
             /                    \
      pageserver              safekeeper quorum
             \                    /
      compute_ctl + external scheduler and routing
```

The first mechanism is the **source-code fork**. Core patches expose or widen hooks that an ordinary extension cannot reach, and they change behavior where correctness depends on PostgreSQL itself. Examples include making the storage-manager table replaceable, carrying relation persistence to that interface, starting from a pageserver-generated `neon.signal` point without a normal checkpoint record, adding information to selected WAL records, arranging shutdown so the walproposer can transmit the final checkpoint, and supporting targeted page redo. [`docs/core_changes.md`](../docs/core_changes.md) inventories these patches and, importantly, describes how each might eventually move upstream or into an extension. The repository's stated direction is to minimize core changes, not to put every Neon feature into the fork.

The fork also adds two executable modes that reveal the hybrid design. `postgres --sync-safekeepers` dispatches through patched startup code into the walproposer module so `compute_ctl` can establish a safe term and LSN before a normal postmaster exists. `postgres --wal-redo` dispatches into `neon_walredo.so`; the pageserver uses that separate helper—restricted with seccomp on supported builds—to reuse PostgreSQL's version-matched redo routines for one page instead of reimplementing every access method in Rust. In both cases the fork supplies an early entry point while a separately built module supplies most of the feature.

The second mechanism is the **shared-preload library** [`neon.so`](../pgxn/neon/Makefile). It is built with PostgreSQL's normal PGXS extension machinery, but `shared_preload_libraries = 'neon'` loads it while the postmaster is starting, before ordinary sessions exist. That early position lets `_PG_init` reserve shared memory, register lightweight-lock tranches, install hooks, define configuration variables, and start background workers. The library supplies the remote storage-manager implementation, page-service communication, Local File Cache, relation-size cache, WAL proposer, prefetch machinery, DDL integration, and related monitoring. The patched core provides safe attachment points; `neon.so` puts most Neon-specific compute behavior behind them.

PostgreSQL 16 and 17 show another split inside this layer. Patched heap code emits Neon-specific WAL records under a custom resource-manager ID, while [`neon_rmgr.so`](../pgxn/neon_rmgr/neon_rmgr.c) registers the redo, description, and decoding callbacks for those records. `neon.so` loads that companion module automatically, and the wal-redo helper loads it for page reconstruction. Core chooses when to emit the richer record; the resource-manager extension supplies the callbacks that Neon-loaded PostgreSQL processes use to interpret it. Neither half alone is sufficient.

The third mechanism is the per-database **SQL extension** created with `CREATE EXTENSION neon`. This uses the same installed module but serves a different purpose. Its versioned `neon--*.sql` files create SQL-visible functions and views such as cluster-size, backpressure, and local-cache introspection. `compute_ctl` creates or upgrades those catalog objects on its configuration connection while applying a compute specification; like every PostgreSQL SQL extension, the objects exist only in a database where that command has run. Merely running `CREATE EXTENSION neon` in a stock, already-started PostgreSQL process would be too late to install the early storage and shared-memory behavior, and the stock core would still lack the required hooks. Likewise, preloading `neon.so` does not by itself create SQL objects in any database. “Preloaded library” and “SQL extension” are two phases that happen to share one binary.

The fourth mechanism lives outside PostgreSQL. [`compute_ctl`](../compute_tools/src/bin/compute_ctl.rs) is launched with the matching patched binary path, obtains a slim basebackup at a chosen LSN, writes `PGDATA` and PostgreSQL configuration, applies catalog changes, starts and monitors the process, and coordinates shutdown. Pageservers implement the versioned page store and page reconstruction. Safekeepers implement replicated WAL durability. The proxy and an external scheduler decide where a compute runs and where clients reconnect. These are services and supervisors, not PostgreSQL extensions.

Neon's remote page integration is therefore closer to an in-process **storage adapter** than to a transparent filesystem shim. PostgreSQL calls a patched, extensible `smgr` interface, and `neon.so` deliberately routes permanent relation operations to the pageserver protocol. Temporary and unlogged files can still use PostgreSQL's ordinary `md` storage manager. Other state, including some SLRU access, does not naturally pass through relation `smgr`; that is why this revision still needs targeted core changes rather than relying on FUSE, `LD_PRELOAD`, or a network filesystem that pretends remote history is a local directory.

The division becomes concrete when mapped to the features in Harbor Bank's design:

| Capability | Patched PostgreSQL core | In-process Neon library | External Neon components |
| --- | --- | --- | --- |
| Execute the transfer transaction | Retains upstream SQL, MVCC, locking, and WAL machinery; carries required WAL-format additions | Installs hooks but does not replace the executor | None on the SQL path until storage or commit is needed |
| Fetch a permanent page after a cache miss | Exposes storage-manager and prefetch hooks and tracks required LSN context | Implements remote `smgr`, pagestream communication, prefetch, and LFC | Pageserver returns page `P` at LSN `L` |
| Acknowledge `COMMIT` across three zones | Supplies WAL and the shutdown/backpressure integration points | Walproposer leads term negotiation, streams WAL, and turns quorum progress into PostgreSQL replication feedback | Safekeepers durably record votes and accept a quorum prefix |
| Replace `ledger-primary` after `az-a` fails | Understands the Neon bootstrap signal and recovery point | Reinstalls remote storage behavior in the new process | Controller, pageserver, `compute_ctl`, scheduler, and proxy attach storage, start compute, and reroute clients |
| Create a branch or PITR view | Runs ordinary PostgreSQL against the selected history | Requests pages using that timeline and LSN contract | Pageserver ancestry and control-plane metadata create the branch without copying all pages |

No one row is achieved by “the fork” alone. In particular, the three-AZ HA property comes from the combination of a WAL-producing PostgreSQL compute, the in-process proposer, one safekeeper per failure domain, recoverable pageserver state, fencing, replacement capacity, and routing automation. A custom binary with all three safekeepers in one zone is not highly available; three well-placed safekeepers without replacement compute orchestration preserve data but do not restore service.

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

The primary code paths for this chapter are `_PG_init` in [`pgxn/neon/neon.c`](../pgxn/neon/neon.c), `pg_init_libpagestore` in [`pgxn/neon/libpagestore.c`](../pgxn/neon/libpagestore.c), the `neon_smgr` table in [`pgxn/neon/pagestore_smgr.c`](../pgxn/neon/pagestore_smgr.c), and custom WAL callback registration in [`pgxn/neon_rmgr/neon_rmgr.c`](../pgxn/neon_rmgr/neon_rmgr.c). In the pinned PostgreSQL 17 fork, [`src/include/storage/smgr.h`](../vendor/postgres-v17/src/include/storage/smgr.h) exposes the hooks, relpersistence argument, and unlogged-build phases; [`src/include/access/neon_xlog.h`](../vendor/postgres-v17/src/include/access/neon_xlog.h) defines the command-ID-bearing records; and [`src/backend/commands/sequence.c`](../vendor/postgres-v17/src/backend/commands/sequence.c) shows `SEQ_LOG_VALS` set to zero. The broader patch inventory is [`docs/core_changes.md`](../docs/core_changes.md), while compute modes are defined in [`libs/compute_api/src/spec.rs`](../libs/compute_api/src/spec.rs).

Next: [Chapter 6 — The Write Path](06-the-write-path.md).
