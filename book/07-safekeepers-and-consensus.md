# 7. Safekeepers and Consensus: What Makes `COMMIT` Durable

Return to Harbor Bank. After it tells a customer that `transfer-742` succeeded, the transfer must survive the loss of an availability zone. Its simplified PostgreSQL transaction is ordinary:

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

Inside PostgreSQL, those statements dirty several 8 KiB pages and generate write-ahead log records. On a conventional server, PostgreSQL can make `COMMIT` durable by flushing WAL to a local disk whose continued existence is part of the machine's contract. A Neon compute node has a different contract: its local files are disposable. A durable commit therefore cannot mean “the compute's disk accepted the write.” It also cannot wait for every changed page to be reconstructed and uploaded to object storage; that would put an object-store round trip in the latency of every transaction.

Safekeepers fill the gap. They are a short-latency, replicated durability layer for recent WAL. The compute's WAL proposer sends WAL to several safekeepers, and PostgreSQL reports success only after a quorum has durably accepted the relevant WAL. Pageservers consume that WAL asynchronously and eventually turn it into long-lived page history in object storage. In other words, the safekeeper quorum makes Harbor Bank's durability promise now; the Pageserver and object store make it economical to keep that promise for years.

## Why replicate the log rather than the pages?

WAL is PostgreSQL's serialization of change. It is compact compared with repeatedly shipping whole pages, it already carries the ordering needed for recovery, and PostgreSQL already knows which WAL position must be durable before a transaction may commit. Neon can therefore leave buffer management and transaction semantics inside PostgreSQL while replacing the durability destination.

The path for the transfer looks like this:

```text
PostgreSQL backend
    | generates commit WAL
    v
local WAL + WAL proposer
    | append to all configured safekeepers
    v
SK-A (`az-a`)   SK-B (`az-b`)   SK-C (`az-c`)
   flushed         flushed          flushed
        \____________|____________/
                 quorum  ----> release PostgreSQL's commit waiter

Later: committed WAL -> Pageserver -> immutable layers -> object storage
```

With three safekeepers, two form a quorum. At 11:07, all of `az-a` becomes unavailable just after the commit response. Safekeeper A disappears with the zone, but B and C preserve a majority containing `transfer-742`. The quorum is not a performance vote; it is an intersection property. Any two majorities of the same three-node configuration overlap. A future writer that consults a majority must therefore meet at least one node that knows the history accepted by the previous majority.

This architecture separates three questions that a single-host database often answers with one `fsync`: Has PostgreSQL produced the change? Has a fault-tolerant quorum made it durable? Has long-term storage incorporated it? A normal Neon commit waits for the second answer, not the third.

## The proposer is part of the protocol

The WAL proposer runs with the primary compute. It behaves like a push-oriented WAL sender and connects to the safekeepers. The safekeepers do not independently choose whatever WAL stream arrives first. Before appending, the proposer establishes that it is the current writer for a particular **term**.

Current protocol structures are visible in [`safekeeper/src/safekeeper.rs`](../safekeeper/src/safekeeper.rs). A proposer first exchanges vote messages. `VoteResponse` includes the safekeeper's term, flush position, and term history. After election, `ProposerElected` communicates the selected history and starting point. Append messages carry the current term, membership generation, begin and end positions, the proposer's commit position, and a truncation position. Responses report local flush and commit positions as well as Pageserver feedback.

The term matters because a process can be alive and still be obsolete. Imagine the network isolates the old compute after term 11. A replacement wins term 12 from a quorum and begins writing. When the partition heals, the old proposer must not append term-11 WAL merely because it still has open TCP connections. Safekeepers that have promised term 12 reject it.

Term history solves a subtler problem. A safekeeper may have flushed WAL that never became committed. Suppose the old proposer sent an extra record only to SK-C and then crashed. C now has the longest byte stream, but that tail was never accepted by a quorum. Election cannot equate “longest” with “canonical.” The proposer compares last-log terms, term histories, and flush positions across a quorum, chooses a safe donor, and brings participants to a common history. Current recovery logic lives in [`safekeeper/src/recovery.rs`](../safekeeper/src/recovery.rs).

There is an additional rule familiar from consensus logs: entries inherited from an older term are not considered committed solely because they happen to exist on a current majority. The current leader first establishes an entry in its own term. The implementation in [`pgxn/neon/walproposer.c`](../pgxn/neon/walproposer.c) computes the quorum position and applies this current-term condition. The exact protocol is more precise than the convenient phrase “wait for two disks.”

## What a safekeeper persists

For each tenant timeline, [`TimelinePersistentState`](../safekeeper/src/state.rs) records the membership configuration, the acceptor's current term and term history, a local starting position, the committed LSN, backup progress, peer and remote-consistency horizons, and eviction state. Frequently changing fields also have an in-memory representation so the service need not rewrite and synchronize the entire control file for every small advance. State transitions are nevertheless designed so a restart can recover a valid persistent state rather than infer consensus from filenames.

The WAL bytes themselves are kept in PostgreSQL-like segment files by [`PhysicalStorage`](../safekeeper/src/wal_storage.rs). Writing and flushing are separate operations. The implementation tracks that the write position is at least the last complete written record and that the last complete written record is at least the last flushed record boundary. These distinctions matter because an arbitrary byte offset in the middle of a WAL record is not a safe replay or commit point.

[`WalAcceptor`](../safekeeper/src/receive_wal.rs) decouples reading proposer messages from disk work and periodically flushes WAL before reporting progress. A safekeeper's `commit_lsn` means more than “the proposer mentioned this number”: it is a record boundary known to be acknowledged by a quorum and locally available on that safekeeper. The safekeeper can have a greater `flush_lsn` containing an uncommitted tail.

Pageservers and read replicas obtain WAL through the send-WAL service in [`safekeeper/src/send_wal.rs`](../safekeeper/src/send_wal.rs). An ordinary sender stops at committed WAL. A recovery operation can deliberately stream farther, up to the appropriate term's flush point, because it is reconciling acceptors rather than exposing database-visible history.

## Failure is a normal protocol path

If safekeeper A fails after `transfer-742` commits, B and C preserve quorum. When A returns, it may be behind. Peer recovery selects a donor only when its last-log term is compatible and no active compute is writing; the code intentionally avoids guessing the future history before an election. A replacement can also obtain sufficiently old WAL from remote WAL backup. [`wal_backup.rs`](../safekeeper/src/wal_backup.rs) chooses an uploader deterministically from reasonably caught-up safekeepers. Duplicate object uploads are acceptable because WAL segments are immutable by identity.

If `ledger-primary` fails immediately after receiving the quorum acknowledgement, the account and transfer pages it dirtied may vanish with it. That is expected. A new compute first elects a safe WAL history and starts from a consistent LSN. Because the same zone loss also removes the active pageserver, storage must attach on a surviving pageserver, load published layers, and ingest the committed WAL from B or C before it can reconstruct those pages. Durability belongs to the log, not to either departed process's cache.

The `az-a` event may be a partition rather than permanent destruction. The old compute could keep producing WAL on its isolated side, and the old pageserver could keep attempting remote operations. A newer term accepted by B and C fences the old proposer when it can reach safekeepers again. A separate pageserver attachment generation fences remote-storage ownership. Consensus does not make both sides active; it gives the surviving majority authority to choose one history.

If two safekeepers fail in a three-node configuration, no majority remains. Rejecting writes is the safe result. Allowing the lone survivor to acknowledge commits would create histories that a later majority could legitimately omit. Consensus buys machine-failure tolerance, not exemption from quorum arithmetic.

Membership can change, but reconfiguration requires its own ordering. The safekeeper membership generation and joint-configuration logic prevent one writer from treating an old set as authoritative while another uses a disjoint new set. Do not confuse this membership generation with the WAL term. A term identifies leadership within a history; a membership generation identifies which voters define a quorum.

Later we will meet a third counter, the Pageserver attachment generation, used to fence stale object-store writers. It has no role in electing the WAL proposer. Keeping these three names separate avoids a surprisingly common architectural misunderstanding.

## When may old WAL be removed?

Safekeepers are a staging durability tier, not the permanent home of all WAL. Deleting too early would turn a Pageserver crash into data loss; retaining forever would eventually fill local disks. The removal horizon therefore joins several consumers' progress.

[`calc_horizon_lsn`](../safekeeper/src/remove_wal.rs) considers the Pageserver's remotely consistent position, remote WAL-backup progress, peer or recovery needs, and local commit safety. In particular, “the Pageserver received it” is insufficient. The Pageserver may have processed records only into volatile state or local layer files. Safekeepers need the generation-validated **remote-consistent LSN**, meaning object storage contains both the required layers and an authoritative index that references them. Chapter 13 follows that publication protocol in detail.

This coupling also explains degradation during an object-store outage. The bank endpoint may continue committing while the safekeeper quorum has disk capacity. Pageserver upload progress then stalls, so the remote-consistent LSN stalls and WAL removal stalls. The system has exchanged an immediate object-store dependency for a capacity buffer, not created infinite availability. Backpressure can slow compute before the buffer becomes dangerous.

Pageserver feedback travels back in append responses and includes received, locally durable, and remotely consistent progress. PostgreSQL's normal synchronous-commit wait is tied to safekeeper quorum progress. Separate lag thresholds may delay writers when downstream ingestion, local durability, or remote durability falls too far behind. Backpressure protects bounded resources; it should not be described as the definition of commit.

## Reading historical documentation carefully

The conceptual overview in [`docs/walservice.md`](../docs/walservice.md) remains useful: safekeepers are the fault-tolerant bridge between compute and object storage, and the proposer is the hub of the normal write path. Some protocol documents use older “epoch,” VCL, or simplified Paxos terminology. The current implementation uses terms, term histories, and membership generations, so those source types should govern precise claims.

The most important conclusion is simple. When Harbor Bank returns success for `transfer-742`, neither object storage nor a reconstructed account page had to be on the critical path. A majority of safekeepers had durably accepted the canonical WAL history. The `az-a` failure can interrupt service while storage reattaches, compute starts, and the proxy reroutes, so RTO is nonzero; it does not erase that acknowledged history.

## Source trail

- [`safekeeper/src/state.rs`](../safekeeper/src/state.rs) defines persistent and in-memory timeline state.
- [`safekeeper/src/safekeeper.rs`](../safekeeper/src/safekeeper.rs) defines terms, term history, and proposer/acceptor messages.
- [`safekeeper/src/receive_wal.rs`](../safekeeper/src/receive_wal.rs), [`wal_storage.rs`](../safekeeper/src/wal_storage.rs), and [`send_wal.rs`](../safekeeper/src/send_wal.rs) implement receipt, durable storage, and downstream streaming.
- [`safekeeper/src/recovery.rs`](../safekeeper/src/recovery.rs) and [`safekeeper/spec`](../safekeeper/spec) cover recovery behavior and formal models.
- [`safekeeper/tests/walproposer_sim`](../safekeeper/tests/walproposer_sim) exercises crash and message-order interleavings.

Next: [Chapter 8, “From WAL to Versioned Pages.”](08-from-wal-to-versioned-pages.md)
