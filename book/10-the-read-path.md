# 10. The Read Path: Reconstructing a Page at an LSN

Several chapters ago, `transfer-742` moved 25,000 cents ($250) from `acct-1001` to `acct-2002` and committed through the safekeepers in `az-b` and `az-c`. At 11:07 the `az-a` failure removed the original compute, safekeeper A, and attached Pageserver. After storage attaches and catches up in a surviving zone, external orchestration starts a replacement `ledger-primary` and the proxy reroutes new connections. Its `shared_buffers` and Local File Cache are empty. Harbor Bank issues a balance query:

```sql
SELECT balance_cents FROM accounts WHERE account_id = 'acct-1001';
```

The index and heap pages required by this query are not local. Yet PostgreSQL must return exactly the page versions belonging to this compute's view of history: newest committed history for a primary, the replay position for a read replica, or a fixed historical position for a static compute.

A Neon read is therefore not merely “fetch block 917.” It is “fetch block 917 from this relation and fork, at an LSN consistent with my execution state.” The LSN is what turns a remote block service into a transactional database storage layer.

## The fast path remains PostgreSQL

PostgreSQL first looks for every needed block in `shared_buffers`. A hit follows the normal PostgreSQL path: pin the buffer, acquire the appropriate content lock, inspect tuples and visibility metadata, and return rows. Neon code is not involved in fetching that page.

This is why a warm Neon workload can behave much like a conventional PostgreSQL workload. Network storage changes misses, not the semantics of every tuple access. It also explains why `shared_buffers` remains important even when storage is disaggregated: it is both a performance cache and the place where PostgreSQL coordinates concurrent page mutation.

On a miss, the buffer manager asks the relation's storage manager to read one or more blocks. [`pgxn/neon/pagestore_smgr.c`](../pgxn/neon/pagestore_smgr.c) dispatches permanent relations to `neon_readv` on PostgreSQL 17 or `neon_read` on older versions. Temporary and unlogged relations take PostgreSQL's local `md.c` path instead.

For permanent blocks, the lookup order is:

```text
shared_buffers
      |
      | miss
      v
completed backend prefetch response
      |
      | miss
      v
Local File Cache
      |
      | miss
      v
pageserver GetPage request
      |
      v
LFC and shared_buffers
```

The order is intentional. A prefetched response may already be sitting in the backend that predicted this read. The LFC avoids a network round trip across all backends on the compute. Only a miss in both places becomes a synchronous pageserver operation.

## Choosing the correct LSN

Before consulting the prefetch ring or issuing a request, `neon_get_request_lsns` computes three related values for each block: `request_lsn`, `not_modified_since`, and a client-side `effective_request_lsn`.

The input is Neon's last-written-LSN cache. When a page is flushed or replica replay observes a WAL record affecting a nonresident page, Neon remembers a conservative LSN for that page. The cache can summarize information at broader scopes when fine-grained entries are evicted. A conservative value may cause extra waiting or layer traversal, but it must never claim that a newer modification did not occur.

On a primary, Neon uses `UINT64_MAX` as `request_lsn`, meaning “the latest version you can validly serve.” This avoids a garbage-collection race in which a finite LSN chosen by compute becomes older than the pageserver's GC cutoff before the request arrives. The page's last-written LSN becomes `not_modified_since` and `effective_request_lsn`.

Before making that request, the primary checks PostgreSQL's local WAL flush position. If the remembered page LSN is ahead of it, Neon calls `XLogFlush`. This is WAL-before-data expressed for a remote read: compute must not ask another component to reproduce a page change whose WAL has not even crossed the local flush boundary.

A read replica uses a different rule. It normally sets `request_lsn` to the last fully replayed LSN. If startup replay is currently processing a record that touched the page, the code distinguishes whether the startup process needs the old page so it can apply that record, or a query backend must wait for replay to finish. The result is a view no newer than replica replay, even when the pageserver already holds primary changes beyond it.

The third mode, a static compute, behaves like recovery pinned to a configured target LSN. Its historical point must be protected with an LSN lease; otherwise pageserver garbage collection could legitimately remove the versions it still intends to read.

## Why send two LSNs?

`request_lsn` says how new the requested view may be. `not_modified_since` is a promise that this particular page did not change between the hint and the requested view. That promise lets the pageserver avoid waiting for unrelated WAL.

Suppose the account page was last changed by `transfer-742` at LSN 120, while the primary history has generated WAL through LSN 200. A naive “page at 200” request might force a lagging pageserver to ingest through 200 before answering. If compute accurately says the page has not changed since 120, a pageserver that has processed 120 can return the page even if unrelated WAL from 121 through 200 is still in flight.

On the pageserver, `wait_or_get_last_lsn` in [`pageserver/src/page_service.rs`](../pageserver/src/page_service.rs) validates this contract. It rejects impossible combinations such as `request_lsn < not_modified_since`, invalid zero positions, and unprotected requests below the GC cutoff. If the pageserver has not reached `not_modified_since`, it waits for that hint. Once it has, it can select an effective read point bounded by its ingested WAL and the requested LSN.

The hint is more than casual optimization. The source explicitly treats behavior as undefined if compute lies about it. A false promise could return an older page while skipping a real modification. This is why last-written-LSN tracking, prefetch validation, and WAL replay integration receive so much care.

`effective_request_lsn` is not sent as the server's version target. Compute keeps it to decide whether a delayed prefetch response is still usable. For a replica it normally equals `request_lsn`. For a primary, whose wire request uses the symbolic maximum LSN, it records the meaningful local boundary associated with the request. Without this separate value, a response begun before another backend modified and evicted the same page could be mistaken for a valid newer response.

## The backend-local prefetch pipeline

Remote latency makes serial block reads expensive. A sequential scan that waits one network round trip per 8 KiB page would waste most of its time between packets. Neon therefore patches PostgreSQL access paths to announce likely future reads and maintains an asynchronous prefetch queue.

The current implementation in [`pgxn/neon/communicator.c`](../pgxn/neon/communicator.c) is deliberately called the “legacy communicator.” Each PostgreSQL backend owns its own ring of in-flight requests and its own pageserver connections. It does not hand ordinary page I/O to the newer Rust communicator background worker.

A prefetch registers a block in a bounded ring, writes a request to the appropriate pageserver connection, and continues without waiting. States progress from unused to requested to received. Later, `neon_readv` consults the ring before LFC. The ring is a performance structure, so wrapping it can discard an old prefetch; correctness falls back to the normal read path.

Responses also need to be drained while a backend is doing other PostgreSQL work. The communicator installs a `ProcessInterrupts` callback that pumps available data at ordinary `CHECK_FOR_INTERRUPTS` sites. A synchronous miss may receive several earlier prefetched responses while waiting for its own. Completed pages can be installed into LFC for other backends even though the ring itself is backend-local.

Vectorized reads improve the path further in PostgreSQL 17. `neon_readv` tracks which blocks a prefetch or LFC lookup already supplied, then asks the communicator only for the remaining blocks. The pageserver can batch related get-page work rather than pay all scheduling and protocol overhead independently.

## The Local File Cache

[`pgxn/neon/file_cache.c`](../pgxn/neon/file_cache.c) stores pages from all relations in one compute-local file. A shared hash table maps relation, fork, and block chunks to file offsets. The default maximum chunk is 128 PostgreSQL blocks, or 1 MiB, which keeps metadata manageable and gives adjacent pages useful locality.

The cache is rebuilt empty on every PostgreSQL start; its mapping is not persisted as durable metadata. A global lock protects the hash and LRU list, and even reads take it exclusively because a hit moves the chunk in the LRU ordering. Actual file I/O occurs outside that critical section. Per-block states—unavailable, available, pending, and requested—plus condition variables prevent one backend from reading a slot while another is still filling it.

LFC has a postmaster-time maximum and a reloadable soft limit. It can expand, evict least-recently-used chunks, and punch holes when the soft limit shrinks. Failure to create or use the cache disables the optimization rather than preventing database service.

Coherence is the hard part. A pageserver response can race with a local update. Before `lfc_prefetch` installs a response, it compares the response's request interval with the current last-written LSN while holding the relevant cache protection. A response based on stale assumptions is discarded. Writes of permanent pages also refresh LFC, so a subsequent local miss can recover the compute's newest image without waiting for pageserver ingestion.

Some deployments optionally offload and prewarm LFC state around compute suspension. That improves the first-query experience, but it does not change the cache's authority. A cold start must remain correct with no restored cache at all.

## Crossing to the pageserver

If neither prefetch nor LFC supplies the account page, `communicator_read_at_lsnv` routes the request to a pageserver shard. The shard function combines relation identity with a stripe derived from block number. Adjacent blocks within a stripe stay together, while relations and stripes distribute across the configured shard count.

Each backend lazily establishes libpq connections to the shards it uses. It negotiates `pagestream_v2` or `pagestream_v3` with the tenant and timeline identifiers, then exchanges binary messages through PostgreSQL COPYBOTH framing. V3 includes a request ID and echoes request fields in the response. A PID and local counter alone can eventually repeat, so checking the echoed relation, fork, block, and LSN fields makes stale-response detection stronger.

The shared shard map can change on SIGHUP. Backends reload connection strings and stripe information from shared memory, allowing page-service relocation or resharding without changing the SQL client's connection. A broken page connection is retried under configured limits; failure eventually cancels the query rather than returning unverified data.

On the pageserver, `handle_pagerequests` is an asynchronous Tokio service. It receives COPY messages, may pipeline and batch requests, waits for the required WAL position, and invokes timeline page reconstruction. That reconstruction searches image and delta layers for the key's history and applies relevant WAL when a complete page image is not already available. Chapter 9 covers layers and reconstruction; the read-path point is that the result is an ordinary PostgreSQL block at a precisely chosen LSN.

The returned page enters LFC and the destination buffer. From there PostgreSQL resumes its normal work: validates the page, follows index offsets, checks tuple visibility, and produces the `balance_cents` value. Remote storage does not participate at row granularity.

## Replicas avoid redundant redo

A physical read replica receives the complete WAL stream from safekeepers, but it does not need to materialize every changed relation page locally. `neon_redo_read_buffer_filter` in `pagestore_smgr.c` checks whether a WAL record's target page is present in shared buffers or LFC. If the page is absent from both, replay can update the last-written LSN and relation-size metadata and skip page-level redo. A later read asks the pageserver for the already reconstructed version.

If the page is resident, replay applies the record so current readers observe PostgreSQL's normal hot-standby behavior. Shared catalog pages are treated more conservatively, because PostgreSQL's own recovery machinery depends on them and an overly aggressive skip could create cross-page inconsistencies. The implementation comment also discusses multi-page WAL records and locking hazards; selective redo is an optimization constrained by PostgreSQL consistency, not a license to ignore WAL.

This explains a seemingly paradoxical design: a Neon replica streams all WAL while also fetching pages from a pageserver. WAL establishes its replay position and updates local state; remote pages let it avoid maintaining a complete relation-file copy.

## Understanding cold-read latency

Our first `SELECT` on the replacement compute can accumulate several costs: storage reattachment has already taken time, and the read may still need to establish a shard connection, wait for pageserver WAL ingestion, download layers from object storage into pageserver caches, reconstruct a page, and cross the network back to compute. An index lookup may repeat this for upper index pages, a leaf page, heap pages, visibility metadata, and transaction-status data. This is why durability can have a zero-data-loss objective for acknowledged WAL while service RTO remains nonzero.

The system attacks different terms with different caches and concurrency. PostgreSQL shared buffers eliminate repeated database-level reads. LFC survives ordinary buffer eviction within one compute lifetime. Backend prefetch overlaps predictable misses, which helps statement-generation scans. Pageserver memory and local disk caches avoid repeated object-store downloads. Image layers shorten long WAL replay chains. Prewarming can restore likely compute working sets. Balance checks, statement generation, fraud analysis, and reconciliation stress different combinations of these paths, so “the read workload” is not one cache profile.

No single cache is required for correctness. This is a useful operational diagnostic: a latency spike with correct results often means a cache layer is cold or pageserver ingestion is behind, whereas a request waiting at an impossible LSN indicates a consistency or configuration problem.

By the time Harbor Bank observes the post-transfer balance, the page may have traveled through several caches, but its identity remains stable: tenant, timeline, relation key, block, and LSN. The acknowledged `transfer-742` survived the loss of `az-a`; client sessions and in-flight requests did not. A request whose commit response was lost must still be reconciled by the application's idempotency protocol. In the next chapter, timeline history becomes the mechanism for creating `risk-model-test` and an `investigation` view from before a suspicious transfer without eagerly copying every page.

## Further reading

The PostgreSQL documentation explains [buffer and page layout](https://www.postgresql.org/docs/17/storage-page-layout.html) and the [visibility rules behind MVCC](https://www.postgresql.org/docs/17/mvcc.html). Neon retains those structures; it changes how a missing block at a required history point is supplied.

## Source trail

The ordered cache and remote-read path is `neon_read`/`neon_readv` plus `neon_get_request_lsns` in [`pgxn/neon/pagestore_smgr.c`](../pgxn/neon/pagestore_smgr.c). Backend prefetch behavior is documented in the leading comments of [`pgxn/neon/communicator.c`](../pgxn/neon/communicator.c), protocol structures in [`pgxn/neon/pagestore_client.h`](../pgxn/neon/pagestore_client.h), and shard connections in [`pgxn/neon/libpagestore.c`](../pgxn/neon/libpagestore.c). LFC internals are in [`pgxn/neon/file_cache.c`](../pgxn/neon/file_cache.c). Server-side validation, waiting, and batching live in [`pageserver/src/page_service.rs`](../pageserver/src/page_service.rs). Regression coverage includes [`test_runner/regress/test_lfc_prefetch.py`](../test_runner/regress/test_lfc_prefetch.py), [`test_runner/regress/test_local_file_cache.py`](../test_runner/regress/test_local_file_cache.py), and [`test_runner/regress/test_pageserver_reconnect.py`](../test_runner/regress/test_pageserver_reconnect.py).

Next: [Chapter 11 — Branching, PITR, and Copy-on-Write](11-branching-pitr-and-copy-on-write.md).
