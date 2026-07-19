# Neon 101: A PostgreSQL Database That Can Leave Its Machine

At 11:07 a PostgreSQL process acknowledges a bank transfer. A moment later its entire availability zone disappears, taking the compute and an attached storage process with it. After a nonzero recovery interval, another PostgreSQL process in a surviving zone answers a balance query from the same durable history. Hours later a risk engineer creates a branch of the database at yesterday's 14:37 state without copying a terabyte of files. Overnight, development computes can stop while the production ledger remains durable.

That is the promise this book sets out to explain. The interesting question is not whether a cloud control plane can start and stop virtual machines. It is how PostgreSQL can keep its transaction semantics when the process executing SQL no longer owns the durable copy of its data pages. Answering that question takes us through PostgreSQL's storage manager, write-ahead logging, quorum durability, a temporal key-value store, page reconstruction, immutable layers, object-storage publication, branch ancestry, garbage collection, sharding, and failure fencing—the use of a newer authority token to reject work from an obsolete owner.

This is a source-guided textbook for senior backend engineers who know how to use a relational database but have not built one. It assumes familiarity with transactions, indexes, replication at an operational level, TCP services, and distributed-system failure modes. It does not assume that the reader knows PostgreSQL's buffer manager, WAL record layout, Paxos, LSM storage, or database recovery. Chapter 2 supplies the minimum PostgreSQL internals needed for the rest of the journey, and later chapters summarize large subjects before pointing to deeper references.

## The version of Neon described here

The book describes repository commit `8f60b04da47ffefe0e52bda2440134b42874eb75`, dated May 25, 2026. Neon evolves quickly. Names, defaults, protocols, and experimental paths can change, so the commit is part of every technical claim. Configuration values in particular are examples from this snapshot, not promises about the hosted Neon service.

The evidence hierarchy is deliberate. Current executable source and tests come first. Module comments and current developer documents come next. RFCs explain motivation and trade-offs, but an RFC may describe a proposal, an intermediate design, or a feature that later changed. Older files under [`docs/`](../docs/SUMMARY.md) remain valuable history, yet some still describe a vector-based layer map, a thread-per-connection page service, or older safekeeper terminology that no longer matches the code. The book calls out these seams instead of blending every era into a false timeless architecture.

The URL that motivated this project, [Neon's PostgreSQL tutorial](https://neon.com/postgresql/tutorial), teaches SQL and application-facing PostgreSQL. This book begins where that tutorial stops. It asks what happens below the SQL interface and across the network after PostgreSQL decides that a transaction should commit or that an 8 KiB page is missing from memory.

There is also an important repository boundary. [`control_plane/`](../control_plane/README.md) is a local development and integration-test control plane. It can start processes on one workstation and is invaluable for learning, but it is not the hosted production scheduler. The open-source proxy, compute manager, storage controller, pageserver, safekeeper, broker, and test harness expose much of the real machinery. The hosted service's complete provisioning, autoscaling, suspend-policy, billing, and fleet orchestration systems are not all present here. Whenever the narrative crosses that boundary, it says so.

## The story we will follow

Our recurring example is the fictional **Harbor Bank**. Its production branch is `main`, and a PostgreSQL compute named `ledger-primary` receives connections through a proxy. The bank records account transfers alongside balance reads, statement generation, fraud and risk analysis, and reconciliation. Traffic rises through business hours, so compute capacity must grow without moving the entire durable database. A risk team creates `risk-model-test` from a known production point; later it creates `investigation` from the instant before a suspicious transfer.

High availability is a requirement, not a bonus in this story. Harbor Bank runs in one AWS-like region with availability zones `az-a`, `az-b`, and `az-c`, placing one of three safekeepers in each zone. At 11:07 all of `az-a` becomes unavailable. The failure removes `ledger-primary`, safekeeper A, and the pageserver actively attached to the bank's tenant shard. Safekeepers B and C retain quorum and the acknowledged history. The storage controller must attach the shard to a pageserver in a surviving zone; external orchestration must start replacement compute there; and the proxy must reroute reconnecting clients. Recovery takes time, but the acknowledged transfer we follow must survive.

The transfer is `transfer-742`: it atomically moves 25,000 cents ($250) from `acct-1001` to `acct-2002` and inserts a row in the `transfers` ledger. When it commits at LSN `0/32A91F0`, that number is not merely a replication statistic. It is a receipt that lets us ask four different questions: has a quorum made the WAL durable, has a pageserver ingested and installed the interpreted record effects, has the pageserver flushed reconstructible state locally, and has remote object storage published an authoritative view containing it? Much of Neon can be understood as careful movement between those receipts.

The simplified SQL in later chapters assumes that Harbor Bank has already implemented the banking rules around it: authorization, sufficient-funds checks, constraints, accounting policy, and an idempotency key for safe retries. Neon preserves PostgreSQL's transactions and its acknowledged WAL history; it does not invent double-entry bookkeeping or turn an ambiguous lost commit response into application-level exactly-once behavior.

We will use “PostgreSQL” for upstream database concepts and “compute” for a PostgreSQL instance configured to use Neon storage. A Neon *timeline* is a branch identity; it is not the numeric PostgreSQL WAL timeline used after promotion. A pageserver *checkpoint* freezes and flushes accumulated history; it is not a PostgreSQL checkpoint. Those overloaded words are dangerous enough that Chapter 4 builds a full vocabulary before the deep dives.

## How the book is organized

The first part builds a mental model. The middle follows the write path, storage transformation, and read path. The final part covers control, failure, operations, self-hosting, source navigation, and design trade-offs.

| Chapter | Question |
| --- | --- |
| [01](01-why-neon-exists.md) | Why is ordinary PostgreSQL hard to make elastic, highly available, and branchable? |
| [02](02-postgres-primer.md) | Which PostgreSQL internals does Neon rely on? |
| [03](03-a-transaction-walks-through-neon.md) | Where does one transaction travel end to end? |
| [04](04-identities-time-and-state.md) | What do tenant, timeline, generation, shard, and all the LSNs mean? |
| [05](05-the-stateless-compute.md) | Which PostgreSQL distribution runs, how do the fork and extension cooperate, and what is actually stateless? |
| [06](06-the-write-path.md) | How does an update become durable without writing its page remotely? |
| [07](07-safekeepers-and-consensus.md) | How does a safekeeper quorum fence writers and preserve WAL? |
| [08](08-from-wal-to-versioned-pages.md) | How is PostgreSQL WAL transformed into a page-keyed history? |
| [09](09-pageserver-storage-engine.md) | How do layer files index the key-by-LSN plane? |
| [10](10-the-read-path.md) | How is an 8 KiB page reconstructed at a requested LSN? |
| [11](11-branching-pitr-and-copy-on-write.md) | Why are branching and point-in-time recovery the same primitive? |
| [12](12-maintenance-retention-and-space.md) | How do flush, compaction, GC, and retention differ? |
| [13](13-object-storage-and-crash-consistency.md) | How does object storage become authoritative without transactions? |
| [14](14-sharding-placement-and-migration.md) | How are tenant shards placed, split, and moved? |
| [15](15-serverless-lifecycle-and-proxy.md) | What happens when a client wakes a sleeping endpoint? |
| [16](16-protocols-apis-and-security.md) | Which protocols and trust boundaries join the components? |
| [17](17-failure-recovery-and-consistency.md) | What survives each important failure? |
| [18](18-operating-and-observing-neon.md) | Which signals reveal lag, pressure, and unhealthy state? |
| [19](19-building-running-and-testing.md) | How can a developer build, test, and experiment with the source? |
| [20](20-running-your-own-neon-cluster.md) | How can an operator assemble a self-hosted Neon cluster? |
| [21](21-guided-source-tour.md) | Where should a new contributor enter the code? |
| [22](22-tradeoffs-and-next-questions.md) | What does the design buy, and what price does it pay? |
| [90](90-glossary.md) | What does each overloaded term mean in this book? |
| [91](91-references.md) | Where can each subject be studied in greater depth? |

The chapters are meant to be read in order once. After that, the write story in Chapters 6–9, the read story in Chapter 10, and the failure matrix in Chapter 17 work as independent references. Each technical chapter ends with a “Source trail.” Those links are not decorative citations; they are suggested breakpoints for reading the implementation. Start at the named symbol, follow types rather than directories, and use the linked integration test to see the component in a complete environment.

## About the labs

The repository's test harness is itself an executable architecture document. A `NeonEnv` is a small cloud-in-a-box containing pageservers, safekeepers, computes, a broker, a storage controller, and optional remote storage. Instead of inventing a parallel tutorial framework, the labs reuse `cargo neon`, existing pytest fixtures, narrow Rust tests, HTTP status endpoints, metrics, and preserved layer files.

On the source snapshot used for this book, the narrow `utils::lsn::tests::test_lsn_strings` Rust test and all 51 `pageserver_api` library tests executed successfully. The PostgreSQL 14--17 submodules were initialized at their pinned revisions so the fork integration could be inspected. The complete service build and Python cluster labs were not run. Chapter 19 labels commands that were run during preparation separately from longer integration experiments intended for the reader. That distinction matters: a plausible command is not the same as an observed result.

Some labs deliberately stop or fail local processes. Run them only in the repository-created development environment, never against a service containing valuable data. Chapter 20 uses stronger language around self-hosting because a local demo topology is not automatically a production system. Durable controller metadata, quorum placement, object-storage policy, secrets, upgrades, backups, and failure testing all become the operator's responsibility.

## The central idea to carry forward

Neon is easiest to misunderstand when described only as “PostgreSQL with separated compute and storage.” That phrase names the result, not the mechanism. The mechanism is a chain of independently useful transformations:

```text
SQL changes a PostgreSQL page
        ↓
WAL describes the change and receives a quorum durability receipt
        ↓
the pageserver indexes the change by logical key and LSN
        ↓
immutable layers publish reconstructible history to object storage
        ↓
any authorized compute can request page(key, LSN)
```

Once `page(key, LSN)` is a service rather than a local file read, a compute becomes replaceable and history becomes addressable. Branches, point-in-time recovery (PITR), scale-to-zero, and fast replacement are consequences of that property. They are not independent tricks.

Continue to [Chapter 1: Why Neon Exists](01-why-neon-exists.md).
