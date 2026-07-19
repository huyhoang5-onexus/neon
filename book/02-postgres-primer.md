# 2. The PostgreSQL Internals Neon Needs

Harbor Bank's `accounts` and `transfers` tables look like rows and columns to its developers. PostgreSQL's storage machinery sees something less semantic: relations split into forks, forks split into numbered 8 KiB blocks, blocks cached in shared buffers, and a sequential WAL stream describing physical changes. Neon separates compute from storage at this lower boundary. To understand Neon, we therefore need to follow one ledger row until it becomes a page modification and a WAL position.

This chapter is intentionally selective. PostgreSQL internals fill books. We will cover the pieces that cross Neon's network or determine its correctness: tuples, pages, relation identity, relation forks, the buffer and storage managers, MVCC and vacuum, WAL, LSNs, checkpoints, recovery, side structures, and replication. Query planning, lock implementation, and individual index algorithms deserve their own study; Neon mostly preserves them inside the compute.

## From SQL names to storage objects

Start outside and walk inward. In PostgreSQL, a **cluster** means one server installation and its collection of databases, normally rooted in one `PGDATA` directory. It does not mean a consensus group or a horizontally distributed SQL cluster. A cluster contains databases; a database contains schemas; a schema is a namespace containing tables and other objects. A client connection enters one database and resolves a name such as `public.accounts` through a schema search path.

The storage code often says **relation** where an application developer says table or index. A relation is a PostgreSQL object with block-addressable storage. The `accounts` table has a heap relation for ordinary row versions and a separate relation for each index. A large value may spill into a companion TOAST table and its index, which are relations too. One SQL table can therefore fan out into several physical relations. Conversely, views are relations in PostgreSQL's catalog vocabulary but ordinary views have no heap storage of their own. The context tells you whether “relation” means the broad catalog category or a block-backed storage object.

PostgreSQL calls the ordinary table representation a **heap**. Here *heap* means an unordered collection of pages; it is not the binary-heap data structure from an algorithms class. Rows are not kept in primary-key order. An index finds a row version by a physical tuple identifier, usually written as a pair `(block number, item number)`. The table can move or replace that physical version over time even though the application's primary key remains `acct-1001`.

A **row** is the logical SQL idea. A **tuple** is a stored record, and for a heap it represents one physical version of a row. The difference matters because an `UPDATE` commonly leaves the old heap tuple in place and creates a new tuple. Both can coexist while different transactions decide which one they may see. PostgreSQL also has *index tuples*, compact records that hold indexed values and point toward heap tuples. “Tuple” therefore does not always mean “one complete application row.”

Imagine the bank database as a records office. `accounts` describes a kind of form, not one filing cabinet. Its heap is a cabinet of numbered drawers; each drawer is a page. A heap tuple is one filled-in revision of an account form. A B-tree index is a separate card catalog whose cards point to a drawer and slot. The analogy is useful for physical location, but it breaks at concurrency: PostgreSQL deliberately keeps multiple revisions and lets a transaction snapshot decide which revision exists for that reader.

## From a relation to an 8 KiB page

A **page** is the fixed-size byte container PostgreSQL reads, locks, caches, WAL-logs, and writes as a unit. A **block number** is the page's address within one relation fork. Source and documentation often use *page* for the contents and *block* for the numbered slot, then casually use the words interchangeably. The default page size is 8 KiB. It is a storage transfer unit, not an application record: one page normally holds many tuples, and one oversized SQL value can be moved to TOAST storage rather than fitting inline.

The physical identity of an ordinary relation page includes a tablespace OID, database OID, relation file number, fork number, and block number. An OID is a PostgreSQL-assigned numeric object identifier. A tablespace chooses a physical storage location; the database and relation identifiers disambiguate objects that may have the same SQL name. Large relations are split into segment files on a conventional filesystem, but logical block numbering continues across those files. PostgreSQL code usually reasons about the relation and block, not about which segment filename happens to contain the bytes.

A relation can have several **forks**. A fork is a sidecar stream of numbered pages belonging to the same relation, not a Git fork, an operating-system `fork()` call, or a Neon database branch. Think of the main filing cabinet plus small companion ledgers that help staff use it efficiently. All carry the same relation identity but have different fork numbers and purposes.

The `main` fork contains heap or index data. The free-space map (`fsm`) is a compact search aid saying roughly which heap pages have room for another tuple, so an insert need not inspect every page. A heap relation's visibility map (`vm`) has bits for pages known to contain only tuples visible to all transactions, and pages whose transaction IDs are safely frozen. Those bits let index-only scans skip heap visibility checks and let vacuum skip work that is already safe. An unlogged relation has an initialization fork (`init`) used to restore the relation after a crash, because unlogged main-fork changes are deliberately not crash durable. A map is derived bookkeeping, not a second copy of table rows, but changing a heap tuple can require its companion maps to change too.

An 8 KiB heap page contains a header, an array of item identifiers, free space, tuple data growing from the opposite end, and optional special space. The item array is like a slot directory at the front of the drawer: an index can point to slot 7 while PostgreSQL moves that tuple's bytes within the page during cleanup. A tuple identifier remains `(block, slot)`, not a byte offset. The header's `pd_lsn` records the WAL position of the last change applied to that page. An index page has access-method-specific contents, but it shares the block abstraction and page LSN. PostgreSQL's official [page-layout documentation](https://www.postgresql.org/docs/17/storage-page-layout.html) is the right next read if the internal arrangement is unfamiliar.

Follow the simplified `INSERT` of the `transfer-742` ledger row. PostgreSQL forms a heap tuple containing values and a tuple header, consults the free-space map for a candidate page, pins that page in shared buffers, and installs the tuple in a free item slot. It also changes every relevant index relation by inserting index tuples, and it may clear the heap page's all-visible bit. These pages become **dirty**, meaning memory is newer than their durable materialized copy. PostgreSQL generates WAL records sufficient to redo the changes before any dirty page is allowed to become the only durable representation. One SQL statement has already touched several physical objects, which is why Neon cannot treat a business key such as `transfer-742` as its remote storage unit.

Neon does not use a row's primary key as the storage-service key. The pageserver must serve PostgreSQL's physical pages for all access methods, including pages whose logical contents it cannot interpret as application rows. Neon encodes the physical relation identity and block number into a `Key`; metadata and non-relation structures occupy other key ranges. Chapter 9 opens that encoding. For now, think of the boundary as:

```text
(tablespace, database, relation, fork, block) → one versioned 8 KiB value
```

## Shared buffers and the storage manager

When an executor needs a tuple, PostgreSQL **pins** the containing page in its shared buffer pool. A pin is a short-lived promise that the cache slot will not be reused while this operation accesses it; locks and latches separately coordinate what concurrent workers may do to the contents. If the page is already resident, no storage call occurs. If it is missing, the buffer manager asks the relation's storage manager, or *smgr*, to read the block. The standard `md` storage manager maps the request to local relation files. A modified buffer becomes dirty and can be written later; a commit does not normally wait for every dirty page.

This interface is where Neon changes the meaning of a miss. Patched PostgreSQL exposes hooks that let the `neon` extension choose a remote-aware storage manager for permanent relations. A miss can be satisfied by a disposable Local File Cache or by a pageserver request. Temporary and unlogged data retain local treatment where their PostgreSQL semantics allow loss. Writes to permanent pages update local caches and page-LSN knowledge, while durable change travels through WAL rather than a synchronous remote page-write call.

The word “stateless” should already feel less absolute. A running compute has shared buffers, backend processes, locks, local relation-like files for some persistence classes, WAL staging, transaction side state, and caches. What makes it replaceable is that authoritative permanent relation history is not entrusted to those local files. Chapter 5 makes that distinction exact.

## MVCC: several physical tuples, one logical row

PostgreSQL uses **multi-version concurrency control**, or MVCC, so readers do not normally block writers merely to preserve a stable view. Updating a heap row usually creates a new tuple version rather than overwriting the old logical row in place. The pre-transfer and post-transfer versions of the `acct-1001` row can sit in the cabinet together. Each heap tuple header carries transaction IDs—most importantly the creating transaction in `xmin` and the deleting or superseding transaction in `xmax`. These are numeric transaction identities, not wall-clock timestamps.

A query receives a **snapshot** describing which transactions were complete, in progress, or in its future when the snapshot was taken. It combines that snapshot with tuple headers and transaction-status data to decide visibility. Under `READ COMMITTED`, successive statements can receive different snapshots; stronger isolation levels retain a more stable view. A snapshot is therefore a logical concurrency boundary, not an LSN and not a literal copy of every row.

An update can leave an index entry pointing at an old tuple and add another entry for the new one. PostgreSQL's heap-only-tuple, or HOT, optimization can avoid new index entries when indexed columns are unchanged and the new tuple fits on the same heap page; the old tuple links to the new version. Either way, old versions consume space until no transaction can need them.

For Neon, the important consequence is that PostgreSQL pages already contain the tuple versions needed for PostgreSQL's MVCC rules. The pageserver does not implement SQL snapshots or choose visible rows. It reconstructs the requested physical page at an LSN; the compute interprets tuples using its PostgreSQL snapshot and transaction state.

Do not confuse these two dimensions of versioning. PostgreSQL MVCC versions logical tuples so concurrent transactions can see different database states. Neon versions physical keys across WAL positions so a compute or branch can request a page from a particular history point. The mechanisms interact, but an LSN is not a transaction snapshot and a Neon layer is not an MVCC tuple store.

Transaction status is not stored only inside heap pages. PostgreSQL uses **SLRU** structures—small specialized page stores with their own caching and segment files—for `pg_xact`, multitransaction membership, subtransaction ancestry, commit timestamps, and related state. Think of `pg_xact` as the authoritative register that says whether a numbered transaction committed or aborted after its number appears on many tuples. “Simple least-recently used” names the cache-management family; it does not mean this state is unimportant or safely disposable.

Relation maps, two-phase transaction files, replication slots, logical snapshots, and replication origins add other state. Some bypass the ordinary buffer manager. Making compute disposable therefore requires more than replacing heap-file reads. Neon's PostgreSQL patches add WAL logging or on-demand reconstruction for state that upstream can safely keep only in local files. The inventory in [`docs/core_changes.md`](../docs/core_changes.md) exists largely because these edges violate a simplistic “all data is an 8 KiB relation page” model.

For a full treatment of PostgreSQL concurrency, read the official [MVCC chapter](https://www.postgresql.org/docs/17/mvcc.html) and transaction-processing internals. The book will return only to the parts that affect basebackup, WAL ingestion, standby horizons, and garbage collection.

## VACUUM: collecting versions that no reader can need

MVCC deliberately creates obsolete physical versions. **VACUUM** is the maintenance process that proves old heap tuples are no longer visible to any relevant transaction and makes their space reusable. It also removes or marks dead index entries, repairs the free-space map, and updates visibility-map facts. **Autovacuum** is the background launcher and worker system that schedules `VACUUM` and `ANALYZE` based on table activity and transaction-age safety. `ANALYZE` samples data to refresh planner statistics; it is related operationally but solves a different problem.

Return to the records-office analogy. MVCC lets every visitor keep using the edition of a form that was current when their research began. VACUUM is the archivist who waits until no allowed visitor can cite an old edition, removes obsolete catalog cards, and marks the drawer space reusable. The archivist cannot act merely because a newer form exists; a long-running transaction, replication slot, or standby may still need the old one. The analogy breaks in one important way: ordinary VACUUM usually reclaims slots for reuse *inside* relation files. It does not necessarily make the operating-system file smaller. `VACUUM FULL` rewrites and locks the table to return space more aggressively, with very different cost.

VACUUM also **freezes** sufficiently old transaction IDs. PostgreSQL transaction IDs are finite and compared with wraparound-aware arithmetic. Once a tuple's creator is so old that every possible current transaction must see it as committed, freezing replaces that aging dependency with a permanent fact. Anti-wraparound vacuum is correctness work, not optional tidying; if PostgreSQL cannot keep transaction ages safe, it eventually refuses ordinary writes rather than risk visibility corruption.

This yields three different meanings of “garbage collection” in our system. PostgreSQL VACUUM removes dead *logical row versions from current heap and index pages*. Pageserver GC removes old *physical page history below retention horizons*. Object-storage deletion reclaims *immutable layer objects that an authoritative index no longer references*. One does not substitute for another. A write-heavy Neon database can still suffer table or index bloat if autovacuum is misconfigured, even while pageserver compaction is healthy.

The distinction also explains a useful time-travel property. Suppose VACUUM removes an obsolete tuple on today's page at LSN `V`. A Neon branch created at an earlier retained LSN can reconstruct the pre-`V` version of that physical page, where the tuple still exists, and PostgreSQL then applies the historical snapshot rules of that branch. The current database no longer needs the tuple, but retained physical history can still contain it until Neon's branch and PITR policy permits pageserver GC.

PostgreSQL's official [routine vacuuming guide](https://www.postgresql.org/docs/17/routine-vacuuming.html) is the best next read. For this book, remember the contract: VACUUM decides which tuple versions may disappear from the current PostgreSQL state; Neon decides how long older physical states remain reconstructible.

## WAL: change before data

Write-ahead logging rests on an ordering rule: the WAL describing a change must reach durable storage before the changed data page is allowed to become the only durable representation of that change. This lets PostgreSQL acknowledge a transaction after flushing its commit WAL without synchronously flushing all dirty heap and index pages. If the process crashes, recovery starts from a known checkpoint state and redoes subsequent WAL records.

In the records office, WAL is a numbered change journal written before staff trust the edited filing drawers. “In drawer 7, replace slot 3 with this new tuple version” reaches the protected journal first; the drawer itself can be rewritten later in a batch. A commit receipt proves the required journal prefix is durable, not that every affected drawer is already rewritten. The analogy has two limits. WAL is physical recovery data, not a human-readable SQL audit log, and a journal is not an efficient permanent substitute for every cabinet: recovery still needs a sufficiently recent base state plus the later journal.

WAL is a sequential byte stream stored in segment files, commonly 16 MiB each. A Log Sequence Number is a 64-bit byte position in that stream, displayed as two hexadecimal halves such as `0/32A91F0`. LSNs can be ordered and subtracted. The difference between two LSNs is an amount of WAL, not an elapsed duration and not necessarily an amount of changed table data.

A WAL *record* describes one atomic recovery action. It has a start and end position, a resource-manager type, and payload whose form depends on the operation. One record can affect several pages. The record may carry block references and deltas, or a **full-page image (FPI)**: a complete copy of one page embedded in WAL. PostgreSQL normally logs an FPI the first time a page changes after a checkpoint. If a crash causes a **torn write**, where only part of an 8 KiB data page reaches storage, redo can begin from the complete logged image rather than trying to interpret inconsistent old-and-new bytes. An FPI is one recovery starting page, not a whole-database backup and not the format of every change.

The page header's LSN is part of redo idempotence: recovery can avoid reapplying a record to a page that is already at or beyond it. Neon also needs page-specific LSN knowledge to formulate safe remote requests. If compute knows that a page has not changed since LSN X, it can tell the pageserver. The pageserver may avoid waiting for all WAL through a later request LSN as long as it has ingested through X. If that hint is wrong, correctness is no longer guaranteed, which is why the last-written-LSN machinery is treated as an invariant rather than a cache hint in the casual sense.

Neon WAL is produced by PostgreSQL and remains physical PostgreSQL WAL, but it is not byte-for-byte interchangeable with an unpatched server in every case. Neon's PostgreSQL source-code fork adds information and records needed when local pages and auxiliary files are disposable—for example a **command ID**, the ordinal of a statement or command within one transaction that PostgreSQL visibility rules use to order that transaction's own effects, in some heap records. A command ID is not the transaction ID. The fork also WAL-logs otherwise-local replication state. The pageserver's decoder dispatches by PostgreSQL major version, and WAL redo sometimes invokes a matching PostgreSQL binary because only PostgreSQL fully understands its record semantics.

The official [WAL introduction](https://www.postgresql.org/docs/17/wal-intro.html) and [WAL internals](https://www.postgresql.org/docs/17/wal-internals.html) give the upstream model on which the rest of this book depends.

## Commit, flush, checkpoint, and recovery

Four verbs that sound similar mark different boundaries.

A backend *inserts* a WAL record into shared WAL buffers. PostgreSQL *writes* WAL bytes toward the operating system and *flushes* them to the required durable boundary. With synchronous commit, the client does not receive success until the commit record satisfies the configured durability rule. In ordinary PostgreSQL that commonly means local WAL flush, plus any synchronous standbys. In Neon the walproposer presents the safekeeper quorum as the synchronous durability destination.

A PostgreSQL *checkpoint* is a coordinated recovery bookmark. PostgreSQL records a checkpoint position while ensuring the required older dirty state reaches data files, so a future restart can begin from that newer base and replay later WAL. It is **fuzzy**: normal transactions and page changes continue while checkpoint work proceeds. It is neither a transaction snapshot nor a moment when the whole database pauses and every page becomes identical to one instant. Checkpoints bound crash-recovery work and help make older WAL recyclable, subject to replication and backup requirements.

A pageserver checkpoint is different. The pageserver freezes accumulated per-key history, writes it into an immutable layer, and advances its local durable boundary. It is transforming WAL-derived versions into its own storage format. It neither runs PostgreSQL's checkpointer nor means that a PostgreSQL checkpoint record was just generated. This book usually says *freeze and flush* when ambiguity is possible.

Recovery in conventional PostgreSQL reads the last checkpoint and **redoes** later WAL into local pages. Redo moves a trusted base page forward by replaying recovery actions; it does not mean undoing a transaction or reading history backward. A Neon compute cannot assume a complete durable local data directory or an upstream checkpoint-start sequence. At startup, `compute_ctl` first learns an authoritative LSN from safekeepers, requests a slim basebackup at that exact LSN, and starts patched PostgreSQL using Neon-specific recovery scaffolding. Relation pages can arrive later on demand. Pageserver recovery is another process again: it loads an authoritative remote index and local cached layers, then reingests retained safekeeper WAL after its consistent point.

These nested recovery stories are easier to follow once every component's LSN is named, which Chapter 4 will do.

## Base backups and physical replication

An upstream physical **base backup** is a starting kit of database files paired with enough WAL to make their concurrently copied state consistent at a defined recovery point. It is not just a directory copy whose individual files necessarily came from one frozen instant. A physical standby restores such files and continuously replays WAL. It reproduces physical state rather than logical SQL statements.

Neon keeps the protocol idea but changes the artifact. The pageserver's default basebackup is *slim*. It emits the directories, generated control information, configuration placeholders, transaction and auxiliary state needed for startup, unlogged initialization data, and a bootstrap WAL segment. It does not normally copy every permanent relation block into compute's `PGDATA`; those blocks already live as reconstructible pages in Neon storage. Calling this operation `pg_basebackup` would hide the essential difference.

A Neon read replica still consumes physical WAL. Its replay LSN defines the database state it may observe. Redo updates pages already present in its buffers where needed, while a later miss can fetch the appropriate page from the pageserver at the replica's replay position. WAL also drives catalog and transaction state, invalidation, and recovery progress, so the replica is not merely a historical page client.

Logical replication adds another twist. Logical decoding needs WAL that may have been recycled from compute's disposable local `pg_wal`, plus persistent slot and snapshot state. Neon's on-demand WAL reader can fetch missing segments from safekeepers, and Neon's PostgreSQL source-code fork WAL-logs additional logical state so it can reappear after compute replacement. Chapter 5 returns to these cases; the main lesson here is that “the database” includes recovery metadata beyond user relation pages.

## The two timeline meanings

PostgreSQL uses a WAL timeline ID to distinguish histories after recovery or promotion. Segment filenames include it; a standby follows a timeline history file when a new primary diverges. A Neon *timeline* is the storage identity behind a user-visible branch. It has a 16-byte `TimelineId`, an optional ancestor Neon timeline, and an ancestor LSN. The two concepts can coexist: a Neon timeline's PostgreSQL WAL has its own consensus terms and may contain PostgreSQL timeline metadata.

When this book says “parent timeline” or “branch timeline,” it means Neon. When it means PostgreSQL's promotion history, it says “PostgreSQL WAL timeline.” Likewise, an *endpoint* is the service/control-plane identity of a compute attachment to a branch; it is not a TCP endpoint in the generic networking sense.

## The abstraction Neon needs from PostgreSQL

We can now state the interface that makes separation possible. PostgreSQL must be able to say, “I need physical key K at a database-consistent LSN R, and I know K has not changed since H.” It must durably emit every permanent change as WAL before losing local page state. The storage side must retain enough information to answer `get(K, R)`, waiting if it has not ingested through the safe point, and must return auxiliary state sufficient to bootstrap PostgreSQL at a chosen LSN.

```text
read:   get_page(relation identity, block, request_lsn, not_modified_since)
write:  append PostgreSQL WAL → quorum durability → asynchronous page-history ingest
start:  choose authoritative LSN → slim basebackup@LSN → fetch pages on demand
```

The rest is a long proof that these three lines remain true under concurrency, branches, compaction, crashes, object-store behavior, and moving ownership.

## Source trail

Read [`pgxn/neon/pagestore_smgr.c`](../pgxn/neon/pagestore_smgr.c) for the remote-aware storage-manager operations and [`pgxn/neon/pagestore_client.h`](../pgxn/neon/pagestore_client.h) for page-request fields. [`docs/core_changes.md`](../docs/core_changes.md) explains why Neon's PostgreSQL source-code fork exposes hooks and WAL-logs additional state. The pageserver's PostgreSQL key mapping starts in [`pageserver/src/pgdatadir_mapping.rs`](../pageserver/src/pgdatadir_mapping.rs), while the concrete key type lives in [`libs/pageserver_api/src/key.rs`](../libs/pageserver_api/src/key.rs). For upstream grounding, use PostgreSQL's [physical storage](https://www.postgresql.org/docs/17/storage.html), [WAL](https://www.postgresql.org/docs/17/wal.html), and [internals overview](https://www.postgresql.org/docs/17/overview.html).

Continue to [Chapter 3: A Transaction Walks Through Neon](03-a-transaction-walks-through-neon.md).
