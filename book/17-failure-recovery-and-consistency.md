# 17. Failure, Recovery, and Consistency

At 11:07, in the middle of Harbor Bank's business-hour transfer burst, `az-a` disappears. The failure takes the `ledger-primary` compute, one of three safekeepers, and the attached pageserver with it. The pageserver had been several seconds behind the safekeepers, and the regional object store had not yet received the newest layers. A traditional runbook might ask, “Which server has the database?” Neon forces a better question: “Which component has made which prefix of history durable, and what must be reconstructed before service resumes?”

That change of question is the heart of Neon recovery. There is no single machine whose filesystem represents the complete truth. Durability moves through stages: PostgreSQL generates WAL; a safekeeper quorum makes a prefix commit-safe; the safekeeper-side, version-aware decoder produces interpreted WAL batches; the pageserver ingests those batches and installs their effects as versioned page data; immutable layers and an index are uploaded to remote storage. Local compute and pageserver disks accelerate work, while the protocol defines how their state can be rebuilt.

This chapter is not a promise of a particular hosted-service SLA. It develops the consistency model visible in this repository and shows how to reason about failures. Detection times, deployment redundancy, object-store guarantees, and the external cloud control plane determine the actual recovery time of a real installation.

For this story, high availability is a requirement rather than a pleasant consequence of cheap compute replacement. The region has `az-a`, `az-b`, and `az-c`; one safekeeper is placed in each zone; the attached pageserver has warm secondary locations in other zones; durable layers are held in a regional object store; and the surviving zones reserve enough capacity for replay and a replacement compute. Those placement facts, plus automated detection, controller reconciliation, external compute scheduling, and proxy rerouting, form the HA design. Three safekeeper processes or two pageserver copies placed in one zone would not survive that zone's loss.

```text
BEFORE 11:07
az-a: ledger-primary + SK-A + PS-attached
az-b:                  SK-B + PS-secondary
az-c:                  SK-C + PS-secondary
       \____________ regional object store ____________/
       \________ HA controller DB + routing plane _____/

AFTER az-a is lost
az-a: [lost: ledger-primary, SK-A, PS-attached]
az-b: SK-B ─┐       PS-secondary -> newly attached PS
            ├ quorum                         |
az-c: SK-C ─┘       reserved capacity -> replacement compute
                                                |
                                    proxy -> reconnected clients
```

The lower line is not provided by adding storage processes alone. Harbor Bank must deploy the controller database, scheduler, and routing plane so that `az-a` is not their shared fate, and must configure the recovery workflow that drives the transitions shown after the failure.

## Three different meanings of “safe”

A client sees a transaction commit after the WAL proposer has received durable acknowledgements from a quorum of safekeepers. In the usual three-node topology, that means two safekeepers. This is the transaction durability boundary. The pageserver and object store need not be current at that instant.

The pageserver has its own progress boundaries. `last_record_lsn` is the end of complete WAL records it has ingested and atomically installed into the timeline's readable state; recent values can be backed by an ephemeral file without yet belonging to a durable layer. `disk_consistent_lsn` identifies state flushed consistently to the pageserver's local disk. The **visible** remote-consistent LSN identifies state published durably in remote storage and validated as authoritative for the current attachment generation. The separation is fundamental: readable now, locally restartable, and remotely recoverable are not synonyms.

Safekeepers retain the bridge between the quorum-committed prefix and the remotely recoverable pageserver prefix. When remote progress advances, feedback allows old WAL to be removed. If remote uploads stall, that retained interval grows. This is why an object-store outage can become a safekeeper disk incident even though object storage is not on the synchronous commit path.

It is useful to write the normal ordering as a set of inequalities rather than a timeline with fixed delays. At any observation instant, visible remote-consistent progress cannot legitimately claim data beyond the pageserver state that produced its index, and pageserver ingestion cannot invent WAL beyond what its source serves as committed. Individual status calls are not an atomic distributed snapshot, however. Values collected sequentially can appear to cross because the system advances between calls. Operational checks should look for sustained impossible relationships, not panic over one mixed-time sample.

## Recovery starts from prefixes, not files

WAL is an ordered byte stream. After a proposer or compute crash, the surviving safekeepers may contain different tails. Some tail records may have reached only one node and were never acknowledged to the client. A new proposer establishes a newer term and collects vote responses containing each safekeeper's term, flush position, and term history. Quorum intersection and those histories let it select a safe common history and a suitable donor; it then reconciles missing or divergent uncommitted tails before extending WAL. Older proposers are rejected by safekeepers that promised the newer term, and current-term commit rules prevent an old isolated tail from becoming committed merely because it is long.

This protocol avoids both kinds of failure that matter most. It must not discard a commit that a previous quorum acknowledged, and it must not append a new history after a tail that is incomplete or belongs to a superseded proposer. Older documents, especially [`docs/safekeeper-protocol.md`](../docs/safekeeper-protocol.md), describe related ideas using *epoch*, *VCL*, and *RestartLSN*. Treat that vocabulary as design history. Current message structures and state transitions use terms, term histories, membership generations, flush/commit positions, and donor reconciliation. The TLA+ models under [`safekeeper/spec`](../safekeeper/spec) are the deeper protocol reference.

Pageserver recovery follows another prefix rule. Remote `index_part.json` is the authoritative manifest for a timeline's durable layer set. Layer files referenced by the index must already exist; files uploaded but not yet referenced are harmless orphans. On attach or restart, the pageserver loads the remote index, reuses matching local cache files where possible, downloads missing layers on demand, and reingests WAL newer than the durable point. A crash before an index update may throw away compaction or ingestion work, but it must not create a partially visible layer-map update.

The two recovery mechanisms complement each other. Remote storage supplies an older, compact, immutable database representation. Safekeepers supply the recent ordered log. Neither must contain every byte forever.

## A failure matrix

The following table is a map, not a substitute for tracing a particular incident. “Data safe” refers to transactions already acknowledged under the assumed healthy quorum and durable control metadata.

| Failure | What remains authoritative | Immediate effect | Recovery path |
| --- | --- | --- | --- |
| Compute process or VM | Safekeeper quorum plus pageserver/remote state | Sessions end; no new writes from that compute | Fence the old proposer with a new term, synchronize safekeepers, make the pageserver catch up to the selected LSN, request a slim base backup at that exact point, start PostgreSQL, and reconnect clients |
| One of three safekeepers | Other two form a quorum | Commits can continue, with no additional node-failure margin | Restart or replace the node and copy/reconcile its timeline state before restoring full redundancy |
| Loss of a safekeeper majority | Surviving WAL copies and remote pageserver state | Synchronous commits cannot safely complete | Restore a quorum without inventing a new history; use membership-change/recovery procedures rather than lowering durability ad hoc |
| Pageserver process or local disk | Remote index/layers plus retained WAL | Page misses and compute bootstrap fail; cached compute work may continue briefly | Attach on a healthy pageserver, load remote state, reingest recent WAL, then update compute routing |
| Remote object store unavailable | Local pageserver state and safekeeper WAL | Upload progress stops; reads may continue from resident data; retained WAL and local pressure grow | Restore remote service, drain upload queues, verify remote progress, and only then expect WAL retention to shrink |
| Storage broker unavailable | Existing component state | Fresh safekeeper discovery and status distribution degrade | Restart the stateless broker; publishers and subscribers reconnect |
| Storage controller unavailable | Existing data-plane placements and controller PostgreSQL | Existing compute/storage traffic may continue; create, migrate, failover, and reconfiguration stall | Restore/lead a controller against the durable database, rediscover observed state, and reconcile |

The most important asymmetry is visible here: loss of compute is expected and cheap in data terms, while loss or rollback of the controller database is not. Stateless compute does not mean a stateless system. It means the durable responsibilities have moved to components designed for them.

In the 11:07 event, the safekeepers in `az-b` and `az-c` retain quorum. When Harbor Bank's configured recovery policy or an operator initiates relocation, the storage controller issues a newer attachment generation and promotes or attaches a surviving pageserver location. That pageserver loads the latest authoritative remote index and consumes interpreted batches for the missing committed WAL interval. The external scheduler must then start a new `ledger-primary` in a surviving zone, and the routing integration must give the proxy its address. If any of those actors lacks cross-zone availability, automation, or reserved capacity, the WAL may remain safe while service stays unavailable. That is why a process list cannot prove HA.

## Compute death and split-brain prevention

If a compute dies before a commit record reaches a quorum, the client did not receive a successful commit and must treat the transaction outcome according to ordinary PostgreSQL connection-loss rules: unknown if the response itself was lost, otherwise failed. Neon cannot make the distributed-systems ambiguity of a dropped acknowledgement disappear. Applications should use idempotency or transaction identifiers when retrying externally significant operations.

If the commit was acknowledged, a replacement compute must recover it even if the pageserver has not yet processed it. `compute_ctl` synchronizes safekeepers, obtains a suitable commit LSN, requests a base backup from the pageserver at the chosen point, and starts PostgreSQL recovery. The base backup is a Neon bootstrap artifact, not PostgreSQL's ordinary `pg_basebackup` product.

Apply that distinction to `transfer-742`, which moves 25,000 cents ($250) from `acct-1001` to `acct-2002` and inserts the matching transfers row. If Harbor Bank received commit success before `az-a` failed, the replacement must expose all three effects. If the connection vanished before the service received a conclusive response, the transfer outcome may be ambiguous even though the database chose exactly one outcome. The service must reconnect and query by a durable idempotency key before retrying. Neon protects the database history; PostgreSQL constraints and bank application logic must protect the accounting invariant.

For a brief interval, the old compute may merely be partitioned rather than dead. Safekeeper terms fence WAL writers: a proposer that cannot retain a quorum cannot advance the commit LSN, and once a newer proposer wins a term, old-term writes are rejected. Infrastructure should still terminate stale computes. Consensus is the last line of data-integrity defense, not permission to run uncontrolled duplicate primaries.

## Safekeeper failure is quorum arithmetic

With three safekeepers, one unavailable node leaves a two-node quorum. Writes remain available but the cluster has consumed its failure budget. A second loss removes the majority needed to acknowledge new WAL. Reads whose required pages and WAL are already available elsewhere can still succeed, but claiming normal write availability would be dishonest.

Recovery must respect membership generation and term history. Starting an empty replacement and immediately counting it as a voter could create a quorum that lacks previously acknowledged WAL. Current work for dynamic membership is represented in [`docs/rfcs/035-safekeeper-dynamic-membership-change.md`](../docs/rfcs/035-safekeeper-dynamic-membership-change.md), the storage-controller safekeeper reconciler, and safekeeper pull/copy APIs. Operators should use those tested paths rather than editing connection strings until a majority appears.

Safekeeper local disks are durable working storage, not disposable caches in the same sense as a compute disk. WAL backup to object storage provides another recovery source and bounds permanent local retention, but the protocol still relies on careful selection of a complete history. Monitor disk usage, backup LSN, commit/flush positions, term changes, and membership—not simply process health.

## Pageserver failure and stale attachments

A pageserver is not synchronously replicated by another pageserver. Long-term durability comes from remote object storage, while recent changes remain recoverable from safekeepers. A replacement can therefore come online from an older visible remote-consistent point and catch up. Recovery time depends on how far remote storage lags, how much WAL must be reprocessed, and how much hot data must be downloaded.

Storage-controller secondaries reduce this cold-start penalty by retaining a heatmap-guided cache. They do not create a second authoritative writer. During migration or failover, the controller advances an attachment generation and reconfigures location modes. Generation-suffixed remote objects and validated deletion protect against an old pageserver that returns after the tenant moved. A stale node can still create noise, waste I/O, or delay availability; the invariant is that it cannot make its obsolete view the durable winner or delete newer referenced objects.

If both the pageserver local disk and remote object state are lost beyond the retained WAL horizon, this repository contains no magic reconstruction path. Backups, object-store durability/versioning, WAL backup policy, and disaster-recovery copies must be planned before that event. “The pageserver local disk is a cache” is true only because remote layers and enough WAL exist elsewhere.

## Object-store stalls and backpressure

Object storage is intentionally outside the commit latency path. That does not make it optional. While uploads are blocked, visible remote-consistent progress stops. Safekeepers cannot trim WAL past the safe feedback horizon, the pageserver accumulates local layers and queued uploads, and maintenance work may compete with foreground reads. Eventually configured disk limits, queue pressure, or replication-lag backpressure should slow writers rather than permit silent loss.

The same principle applies between compute and pageserver. A compute can commit WAL that the pageserver has not ingested yet. If it later requests an evicted page at a recent LSN, the pageserver waits for the necessary WAL instead of returning an older version. Persistent lag raises page latency, so Neon can block writes when configured replication write, flush, or apply lag exceeds limits. This converts unbounded recovery debt into visible application backpressure.

Backpressure is not itself the root cause. During an incident, identify which progress boundary stopped first: safekeeper quorum flush, pageserver ingestion, local layer flush, remote index publication, or controller notification. Raising limits merely gives debt more room to grow.

## Controller and broker failures

The storage broker is a stateless gRPC pub/sub multiplexer. Losing it interrupts fresh dissemination of safekeeper timeline information, but it does not erase WAL or placement state. Restarting it and allowing clients to republish is the recovery model. Treating it as a consensus store would assign it guarantees it was not designed to provide.

The storage controller holds rich state in memory but persists safety-critical facts in PostgreSQL. During controller restart, it reloads durable objects, queries pageservers, reconstructs relationships, and reconciles differences. Multiple controller instances coordinate leadership through the database; split-brain may cause availability churn, but generation updates use database transactions so competing controllers cannot independently grant the same fencing history.

This makes controller PostgreSQL a tiny but critical database. It needs durable storage, backups with tested restore procedures, and recovery objectives stricter than its modest size might suggest. Restoring it to an old point while pageservers continue using newer generations is not an ordinary rollback.

## Reasoning about RPO and RTO

The **recovery point objective (RPO)** is the amount of recent data an operator is prepared to lose in a defined disaster. For acknowledged transfers under the quorum and placement assumptions, Harbor Bank's design target is an RPO of zero. That statement is conditional: it assumes the quorum really fsynced, membership was safe, storage was not run with `--no-sync`, and operators did not discard the surviving history. Development flags deliberately violate these assumptions.

The **recovery time objective (RTO)** is the target time to restore an acceptable level of service. It is not one intrinsic Neon number. Compute restart time, pageserver attach time, WAL catch-up volume, remote download bandwidth, controller detection intervals, external scheduling, and proxy cache invalidation all contribute. A warm secondary and reserved survivor capacity can shorten Harbor Bank's interruption; a multi-terabyte cold tenant after simultaneous node loss may be safe yet slow. Capacity planning must reserve recovery bandwidth, not just steady-state bandwidth. Sessions on the failed compute and in-flight responses are lost regardless of the storage RPO.

## Lab: observe two recovery boundaries

**Validation status: not run in this workspace.** It lacks built binaries and the Python dependency environment. These repository tests are the reproducible specification for the exercises.

First run the two pageserver-loss outcomes:

```bash
./scripts/pytest \
  test_runner/regress/test_pageserver_restart.py \
  -k 'lost_and_transaction' \
  -s --log-cli-level=INFO
```

Read the test before interpreting the result. Compare the case in which a transaction cannot be made durable with the case in which its WAL reached the durability boundary. Capture compute, safekeeper, and pageserver logs around the failure, and write down which LSN proves each conclusion.

Then exercise safekeeper recovery in a three-node environment:

```bash
./scripts/pytest \
  test_runner/regress/test_wal_acceptor.py \
  -k 'test_restarts or test_peer_recovery' \
  -s --log-cli-level=INFO
```

Follow term changes and per-node flush positions. The success criterion is not that every node always has the same tail. It is that the recovered cluster chooses a history containing every quorum-acknowledged prefix and rejects a superseded writer.

## Source trail

For current safekeeper recovery, start with [`safekeeper/src/safekeeper.rs`](../safekeeper/src/safekeeper.rs), [`state.rs`](../safekeeper/src/state.rs), [`recovery.rs`](../safekeeper/src/recovery.rs), and [`libs/walproposer`](../libs/walproposer). [`docs/walservice.md`](../docs/walservice.md), the historical [`docs/safekeeper-protocol.md`](../docs/safekeeper-protocol.md), and [`docs/rfcs/004-durability.md`](../docs/rfcs/004-durability.md) supply design context. Pageserver remote consistency is documented directly in [`pageserver/src/tenant/remote_timeline_client.rs`](../pageserver/src/tenant/remote_timeline_client.rs) and [`pageserver/src/deletion_queue.rs`](../pageserver/src/deletion_queue.rs). Controller restart assumptions are in [`docs/rfcs/037-storage-controller-restarts.md`](../docs/rfcs/037-storage-controller-restarts.md). Use the failure-oriented integration tests under [`test_runner/regress`](../test_runner/regress) to distinguish current behavior from older design prose.

Next: [18. Operating and Observing Neon](18-operating-and-observing-neon.md).
