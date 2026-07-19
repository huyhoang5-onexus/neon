# 3. A Transaction Walks Through Neon

At the business-hour peak, Harbor Bank sends `transfer-742` to its `main` branch. The simplified transaction atomically moves 25,000 cents ($250) from `acct-1001` to `acct-2002` and records the transfer:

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

The example assumes that application code and schema constraints have already enforced authorization, sufficient funds, accounting rules, and uniqueness of the transfer's idempotency key. Neon does not supply those banking invariants. It supplies PostgreSQL's atomic transaction and the storage path that must preserve its result.

The application sees one PostgreSQL connection and one successful commit. At 11:07, just after the acknowledgment, all of `az-a` becomes unavailable. The failure takes the `ledger-primary` compute, safekeeper A, and the actively attached pageserver with it. Internally, the transaction has crossed several independently failing processes and changed representation twice. Following it once gives us a map for every later chapter—and shows why the acknowledgment can outlive that zone.

## The cast

The **proxy** accepts PostgreSQL client connections. It resolves an endpoint from TLS Server Name Indication (SNI) or connection parameters, authenticates, asks an external control-plane API where the compute is, and can trigger a wake when the endpoint is suspended. After startup and authentication it forwards PostgreSQL protocol traffic. The proxy is on the client path, not on the compute-to-storage page or WAL paths.

The **compute** is patched PostgreSQL plus the `neon` extension and a management process called `compute_ctl`. PostgreSQL still plans queries, runs transactions, manages locks and MVCC, and caches pages in `shared_buffers`. Permanent relation storage is served by Neon-aware smgr hooks. A compute is associated with one tenant and Neon timeline and has a role such as primary, replica, or static historical compute.

The compute's **WAL proposer** is a PostgreSQL background worker and pseudo-walsender. It connects outward to a configured safekeeper set, establishes the active consensus term, streams flushed WAL, and turns quorum acknowledgement into PostgreSQL synchronous-replication progress.

The **safekeepers** are a small replicated WAL service. Each safekeeper maintains per-tenant-timeline consensus and WAL state. A quorum is the foreground commit-durability boundary. Safekeepers also serve committed WAL to pageservers and replicas, retain it until downstream durability permits removal, and can back WAL up to remote storage.

The **storage broker** is a lightweight gRPC publish/subscribe rendezvous. Safekeepers advertise timeline positions; pageserver WAL receivers subscribe and select a suitable source. The broker is not the durable WAL log and not a consensus database. Losing it delays discovery and reconnection but does not erase the state it describes.

The **pageserver** is a multi-tenant, versioned page store. For each attached tenant shard and timeline, the current ingest path receives version-aware interpreted WAL batches from a safekeeper, validates and maps their effects to PostgreSQL page or metadata keys, stores recent history in ephemeral layers, flushes immutable delta layers, compacts them, creates image layers, and answers page-at-LSN requests. It has local disk and memory, but published remote state is designed to let another pageserver recover the attachment.

**Remote object storage** holds immutable page-layer objects and an authoritative per-timeline index. It is the long-term storage tier and lets pageserver local disk behave as a cache. Safekeepers can separately upload raw WAL. “The database is in S3” is directionally useful but operationally imprecise: recent acknowledged WAL may still rely on the safekeeper quorum while page-layer publication catches up.

The **storage controller** places tenant shards on pageservers, assigns and reconciles safekeeper sets for timeline WAL, issues attachment generations, orchestrates shard splits and migrations, and notifies computes when storage routes change. Pageserver sharding and safekeeper membership are related placement concerns, not the same kind of shard. The controller uses its own durable PostgreSQL database for safety-critical state. The **hosted control plane** performs broader product and compute-fleet orchestration, including endpoint provisioning and suspend policy; its complete implementation is not in this repository. The local [`control_plane/`](../control_plane/README.md) emulates enough of that world for development and tests.

The relationships are easier to see when management and data flow are separated:

```mermaid
flowchart LR
    Client -->|PostgreSQL protocol| Proxy
    Proxy -->|wake / locate| HostedCP[Hosted control plane\nnot fully in this repo]
    Proxy -->|PostgreSQL protocol| Compute
    Compute -->|WAL proposal| SK[Safekeepers\none per AZ]
    SK -->|committed WAL| PS[Pageserver]
    Compute -->|page at LSN| PS
    PS -->|page| Compute
    PS -->|layers + index| Object[(Object storage)]
    SK -->|raw WAL backup| Object
    SC[Storage controller] -. placement / generations .-> PS
    SC -. routes .-> Compute
    SK -. advertise .-> Broker[Storage broker]
    Broker -. discovery .-> PS
```

Solid arrows carry the transaction or page data we will follow. Dotted arrows coordinate locations and discovery.

## Act I: finding a compute

Suppose `ledger-primary` is already running in `az-a`. The proxy parses the connection startup packet, identifies the endpoint, obtains access-control and role information, authenticates the user, retrieves or reuses the compute's address, and opens a second PostgreSQL connection to the compute. It replaces the cancellation key with a proxy-managed key so cancel requests can still be routed safely, then copies protocol traffic in both directions.

If the endpoint were suspended, this act would be longer. A per-endpoint lock collapses concurrent wake requests so the opening traffic spike does not ask the control plane to start the same compute hundreds of times. The proxy retries failures classified as wakeable and invalidates stale node information when a cached address no longer works. The scheduler that chooses the VM and decides idle suspension lives outside the full open-source scope; the proxy contains the wake client and retry boundary, not the fleet policy.

For our first transaction the SQL reaches an ordinary PostgreSQL backend. From here until the backend modifies storage, the engine behaves much like upstream PostgreSQL.

## Act II: rows become dirty pages and WAL

The executor finds the target heap and index pages through the buffer manager. Warm pages may already be in `shared_buffers`. Cold ones follow the read path described later. PostgreSQL locks the row, creates a new MVCC tuple version, updates indexes as required, and marks affected buffers dirty.

For each recoverable change, PostgreSQL inserts WAL records. A record may refer to several blocks: the heap page, an index page, and visibility-map effects can all arise from one logical statement. Neon's patches add or refine logging where disposable local state would otherwise be insufficient. Each touched page's last-written LSN is tracked so later remote reads can be ordered against WAL.

The Neon storage manager does **not** send each dirty 8 KiB page to the pageserver as part of `UPDATE`. It may place a copy in the compute's disposable Local File Cache, but the authoritative outward write is the WAL stream. This is the first representation change:

```text
SQL row operation → PostgreSQL page mutations → ordered WAL records
```

At commit, PostgreSQL ensures the relevant WAL is locally flushed far enough for the walproposer to stream it. The backend then waits on PostgreSQL's synchronous-replication mechanism. In Neon, walproposer feedback advances that wait only when the configured safekeeper quorum has durably accepted the position under the active term.

## Act III: a quorum issues the commit receipt

The walproposer is connected to several safekeepers—commonly three in the canonical production topology. It has already run an election, reconciled term histories, and established a term that fences an older compute from continuing as primary. It sends append messages containing WAL and its view of commit and truncation progress.

Each safekeeper verifies the term and append position, writes WAL to its local segment storage, flushes as required, and responds with positions including its flush LSN. Harbor Bank places A in `az-a`, B in `az-b`, and C in `az-c`. The proposer computes the quorum order statistic. With these three voters, two sufficiently advanced durable responses move the quorum commit position. When `az-a` fails after the acknowledgment, B and C still hold the quorum-backed history.

Only now does the PostgreSQL backend return `COMMIT` to the application. Neither the pageserver nor object storage is on this foreground acknowledgement path. If the pageserver process crashed one microsecond before the reply, the transaction would still be durable in the safekeeper quorum. If only one of three safekeepers had the bytes, it would not be safe to tell the client success.

That distinction answers the first major Neon question:

> A normal commit is acknowledged when the active compute's WAL is durable on a safekeeper quorum, not when changed relation pages have been uploaded to object storage.

Terms make the statement stronger than “two machines wrote some bytes.” A failed proposer can leave a longer uncommitted tail on one node. Recovery chooses a history using term and quorum information, not simply the longest file. Chapter 7 explains the election and donor rules without requiring a full Paxos course.

## Act IV: WAL becomes page history

The safekeepers periodically publish timeline status through the storage broker. A WAL-receiver manager attached to Harbor Bank's timeline subscribes, tracks candidates, and connects to a suitably advanced safekeeper. In this snapshot's current ingestion path, that connection streams interpreted WAL batches produced from version-specific PostgreSQL records on the safekeeper side.

The pageserver validates record order and passes interpreted records to `WalIngest`. This code understands both block changes and database metadata operations. It maps relation block references to Neon keys, duplicates a multi-page record under each affected page key when necessary, handles CLOG—the historical name for PostgreSQL's `pg_xact` transaction-status register—and multixact state, which stores sets of transaction IDs used chiefly for shared row locks, through dedicated key ranges, and collects all changes belonging to a WAL record in a `DatadirModification`.

Publishing a partial record would be dangerous. A reader at the record's end LSN must not see the heap change without its corresponding metadata or index change. The modification is committed through a `TimelineWriter`, and only after the batch is installed does the timeline advance `last_record_lsn`. This is the second representation change:

```text
sequential WAL records → (Neon key, LSN) values and redo records
```

Recent values enter an open ephemeral layer. Despite the older “in-memory layer” name, current value bytes are backed by an append-only ephemeral file while indexes and state live in memory. When size, distance, or time policy says to roll, the pageserver freezes the layer at an LSN boundary. A flush writes an immutable L0 delta layer, atomically updates the local layer map, and advances `disk_consistent_lsn`.

The new layer is scheduled for upload. After required layer objects exist, the pageserver uploads an `IndexPart` that names the authoritative live set and includes timeline metadata. Publication order matters: an unreferenced new object is a harmless orphan, while an index referencing a missing object would make recovery impossible. When the index reflecting a later durable point is visible and its attachment generation has been validated, the pageserver's visible `remote_consistent_lsn` can advance.

Pageserver feedback travels back through the safekeeper connection. Safekeepers use remote consistency, raw WAL-backup progress, peer requirements, and local commit constraints to decide which old WAL segments may be removed. Thus the transaction's long-term journey closes as:

```text
quorum WAL → pageserver key/LSN history → immutable remote layers + index
```

The safekeeper is a durable bridge, not intended as the only permanent archive forever.

## Act V: the page is needed again

After `az-a` disappears, the system cannot immediately answer SQL. The storage controller must move the bank's tenant-shard attachment to a pageserver in `az-b` or `az-c`. That pageserver loads the authoritative remote index and layers, then obtains the newer retained WAL from safekeepers B or C. External orchestration—whose complete hosted implementation is outside this repository—starts a replacement compute in a surviving zone, and the proxy reroutes reconnecting clients. This is a failover with a nonzero recovery time objective, not uninterrupted execution.

Before the new `ledger-primary` incarnation starts PostgreSQL, `compute_ctl` synchronizes with safekeepers and obtains an authoritative startup LSN. It asks the newly attached pageserver for a slim basebackup at that point, creates a fresh `PGDATA` containing required scaffolding rather than all relation blocks, writes Neon configuration, and starts the patched server. Shared buffers and the Local File Cache begin cold.

The application looks up `transfer-742` or reads one affected account. The executor reaches a heap block, finds no shared buffer, and calls the Neon storage manager. The Local File Cache also misses. The communicator chooses the pageserver shard for the relation block and sends a GetPage request containing relation identity, block number, a requested LSN, and a `not_modified_since` hint derived from compute's page-LSN knowledge.

If the pageserver's `last_record_lsn` is behind the required safe point, the request waits. This is why a commit can have succeeded while an immediate cold read briefly waits: durability and page-serving readiness are separate, and serving an old page would be worse than waiting.

Once ready, the pageserver converts the block identity into a key and searches the timeline's layer map from the requested LSN backward. It may visit a recent delta layer, older deltas, and finally an image layer or a redo record that initializes the page. If a needed immutable layer is only in object storage, local disk fetches it on demand. If the current timeline is a child with no value before its branch point, the search descends into the ancestor, clamped at the ancestor LSN.

The search produces a base image plus ordered WAL records for this key. When records remain to apply, the pageserver asks its WAL redo manager to reconstruct the final 8 KiB image. Some Neon-specific changes can be redone in Rust; PostgreSQL-dependent records go to a sandboxed PostgreSQL redo subprocess matched to the timeline's major version. The page returns through the page-service protocol, enters the Local File Cache and `shared_buffers`, and the executor resumes.

Notice what did not happen. PostgreSQL did not restore the whole relation before answering the query. The object store was not asked to interpret WAL. The safekeeper did not serve a page. Each component kept one narrow responsibility.

## The transaction's four receipts

Our transfer passed four positions that operators must not collapse:

| Receipt | What is true | What may still be false |
| --- | --- | --- |
| safekeeper `commit_lsn` | the active history is quorum-durable through the position | the pageserver may not be able to serve the new page yet |
| pageserver `last_record_lsn` | complete WAL records through the position are decoded and visible in the timeline | recent values may be volatile across pageserver crash |
| pageserver `disk_consistent_lsn` | local immutable state is a safe replay base through the position | a different pageserver may still need safekeeper WAL |
| visible `remote_consistent_lsn` | remote layers and authoritative index publish a safe durable view through the position | local caches need not contain those layers |

The exact numerical ordering can briefly be nuanced by batching, projection, and which node's view is observed, but the dependency is conceptual: downstream progress cannot justify discarding the only durable upstream copy. Generation validation prevents a stale pageserver from falsely advertising remote progress that would cause premature WAL removal.

These watermarks are the backbone of the failure chapter. When `az-a` removes both compute and attached pageserver, start from safekeeper consensus, attach storage in a surviving zone, load the remote index, and replay retained WAL. If object storage stalls, commits can continue only while safekeeper capacity and policy tolerate the growing gap. If a page read asks beyond ingestion, wait rather than time travel accidentally.

Because the zone can be partitioned rather than physically destroyed, fencing is essential. A new safekeeper term prevents an isolated old compute from extending WAL if `az-a` reconnects. A newer attachment generation prevents the old pageserver from reclaiming authority over remote state. The system cannot safely obtain availability merely by starting duplicate writers.

## Where control acts without carrying data

The storage controller does not proxy every page and WAL byte. It decides which pageserver owns each tenant shard, which locations should stay warm as secondaries, and which safekeeper set belongs to a timeline. It records an intent state and runs reconcilers until pageservers match it. When placement changes, it notifies compute so a SIGHUP or reconfiguration can replace page-service addresses.

Attachment generations fence remote writes during this movement. An old and new pageserver may overlap during migration or a network partition, but they write generation-suffixed objects. Deletion requires validation with the generation authority. The system chooses a safe leak over an unsafe deletion when validation fails; a scrubber can clean orphans later.

The broker is similarly outside the durable data path. It tells a pageserver which safekeepers claim useful WAL. The pageserver still authenticates and streams from a safekeeper, and safekeeper files remain durable if broker memory disappears. This separation keeps discovery replaceable.

## One sentence per component

By the end of this overview, the shortest accurate descriptions are these. Compute executes PostgreSQL and emits WAL. Safekeepers decide which WAL history is durably committed. Pageservers turn that history into versioned pages and serve them. Object storage holds the published immutable long-term representation. The storage controller moves and fences storage ownership. The broker helps storage processes find one another. The proxy finds and authenticates clients to computes. The hosted control plane decides broader service lifecycle policy.

The rest of the book will repeatedly zoom into one arrow and then return to this map.

## Source trail

The high-level split begins in [`README.md`](../README.md#architecture-overview). Trace compute startup from the module comment in [`compute_tools/src/bin/compute_ctl.rs`](../compute_tools/src/bin/compute_ctl.rs), commit transport from [`pgxn/neon/walproposer.c`](../pgxn/neon/walproposer.c), safekeeper acceptance from [`safekeeper/src/receive_wal.rs`](../safekeeper/src/receive_wal.rs), WAL discovery from [`pageserver/src/tenant/timeline/walreceiver/connection_manager.rs`](../pageserver/src/tenant/timeline/walreceiver/connection_manager.rs), ingest from [`pageserver/src/walingest.rs`](../pageserver/src/walingest.rs), and page serving from [`pageserver/src/page_service.rs`](../pageserver/src/page_service.rs). The remote publication state machine is documented at the top of [`pageserver/src/tenant/remote_timeline_client.rs`](../pageserver/src/tenant/remote_timeline_client.rs). [`test_runner/fixtures/neon_fixtures.py`](../test_runner/fixtures/neon_fixtures.py) assembles these actors into the test harness.

Continue to [Chapter 4: Identities, Time, and State](04-identities-time-and-state.md).
