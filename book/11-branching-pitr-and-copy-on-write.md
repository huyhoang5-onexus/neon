# 11. Branching, Point-in-Time Recovery, and Copy-on-Write

Harbor Bank's production branch is named `main`, and its primary compute is `ledger-primary`. During an investigation, the fraud team notices that `transfer-742` may have been submitted twice. The transaction was meant to move 25,000 cents ($250) from `acct-1001` to `acct-2002` and insert one row into the transfers ledger. Production has continued accepting balance reads, customer payments, and statement requests, so restoring an older database over `main` would be unacceptable. The team wants a second branch named `investigation` that begins immediately before the suspicious transfer while production continues from the present.

**Point-in-time recovery (PITR)** sounds as though production will be rewound. Neon's safer mental model is selecting a retained frame from a recording and beginning a new recording from that frame. The timestamp must first map to a discrete committed WAL position, and the selected history must still be retained. Production keeps moving; the recovered branch diverges. A frame already removed by retention policy cannot be recreated merely by extending the policy afterward.

In a storage system built around one mutable data directory, this sounds like a backup-and-restore job. In Neon it is primarily a metadata operation. The Pageserver already stores page versions by key and LSN. A new branch can name an existing timeline as its ancestor and record the LSN at which their histories diverge. Reads on the child borrow older versions from the ancestor; new WAL on the child creates new versions in child-owned layers.

That is Neon's copy-on-write model. It is not filesystem block cloning, and branch creation does not immediately copy every PostgreSQL page. The shared object is history itself.

## Timeline means branch

A [`TenantShard`](../pageserver/src/tenant.rs) owns a set of timelines. In this context, a Neon **timeline** is the storage identity of a branch. It must not be confused with PostgreSQL's WAL timeline number, which PostgreSQL uses to describe recovery-history forks. A Neon timeline has its own identifier, metadata, layer map, WAL receiver, and lifecycle state.

Child metadata in [`TimelineMetadata`](../pageserver/src/tenant/metadata.rs) records an optional ancestor timeline ID and an `ancestor_lsn`. The in-memory [`Timeline`](../pageserver/src/tenant/timeline.rs) holds a reference to the ancestor and the same branch point. A newly created child can have no data layers of its own. Its initial readable state is defined entirely by the sentence “look at this ancestor no later than this LSN.”

Let production be timeline `main`, and let `L_branch` denote the last complete WAL record at or before the chosen recovery time. The child's view is:

```text
main:         A ---- B ---- C ---- D ---- E ---- F ---->
                            L_branch
                               \
investigation:                 C ---- X ---- Y -------->

Before X, the child reads inherited state at C.
After X, child-owned versions override inherited keys.
Later D, E, and F on main are never visible to the child.
```

When `investigation` updates a scratch table, its WAL is ingested into its own open layer. An untouched page containing part of the accounts table still comes from `main` at `L_branch`. If the child later updates that page, its newer version wins for child reads. There is no eager whole-database copy at either point.

## Creating a branch safely

The branch path starts in [`TenantShard::create_timeline`](../pageserver/src/tenant.rs). The ancestor must be present, active, and not archived. A supplied branch LSN is aligned and cannot predate the ancestor's own branch point. The Pageserver waits until the ancestor has ingested WAL through the requested position, because decoding the child's first WAL may need relation sizes, prior pages, or metadata from that state.

The deeper work happens in `branch_timeline_impl`. It acquires the tenant's GC critical-section lock before validating the branch point. Without that exclusion, this interleaving would be possible:

```text
branch task: confirms that L_branch is readable
GC task:     removes history needed at L_branch
branch task: publishes a child depending on removed history
```

While holding the lock, branch creation checks two cutoffs. The **planned cutoff** describes what current retention policy permits GC to remove. The **applied cutoff** records how far a previous GC run actually progressed. Both matter after policy changes. Increasing PITR from one day to seven days cannot recreate versions already removed under the old one-day policy.

An exact LSN lease can protect the requested point. If the branch point is covered by a live lease, creation may proceed even when ordinary planned-cutoff comparison would reject it. The lease is not a promise to restore arbitrary nearby history; it pins the named LSN for a bounded period.

Once validation succeeds, the child is prepared with metadata naming the ancestor and branch LSN. There are initially no child layers to upload. Nevertheless, the child index metadata is uploaded eagerly. This ordering is essential: another Pageserver attaching the tenant must discover the child before it runs GC on the parent. If the child existed only in one process's memory, another attachment could conclude that no branch needs `L_branch` and delete its supporting history.

The public creation path then waits for the remote upload queue to complete before returning success and activating the timeline. Source comments make the contract unusually explicit: seeing a timeline in an API listing during creation does not itself prove durability; successful completion of the creation request does. A client retry can be recognized as idempotent when its ancestor and branch point match the in-progress or completed operation.

The branch point need not already be remote-consistent on the ancestor. The child metadata can become durable while some recent ancestor WAL still needs to be re-ingested after a Pageserver crash. On reload, the ancestor must become active and catch up to `ancestor_lsn` before the child is used. Metadata establishes the dependency; safekeeper-retained WAL can re-establish its recent materialization.

## How an inherited read works

Suppose `investigation` asks for account page `K_account` at child LSN `L_read`. The child storage engine searches its own open, frozen, and persistent layers first. If those layers provide a base image and all required deltas, reconstruction ends there.

If part of the keyspace remains unresolved, [`get_vectored_reconstruct_data`](../pageserver/src/tenant/timeline.rs) descends into the ancestor. It lowers the query boundary to the branch point. Conceptually, the inherited request is:

```text
ancestor_request_lsn = min(child_need, child.ancestor_lsn)
```

The exact implementation handles ranges of keys and LSNs, but the rule is the same. A later production update cannot leak into the investigation branch. The reader also waits for the ancestor to become active and ingest through the branch point when necessary.

Image-layer absence semantics remain important across ancestry. If a child's image layer covers a key range and omits a key, that proves nonexistence at the image LSN; the read must not descend and resurrect an ancestor object. Some sparse auxiliary key ranges are explicitly non-inherited because their state belongs to the child rather than its lineage.

Branch depth adds potential read work. A child can inherit from a parent that itself inherits from another timeline. Production systems therefore sometimes materialize history or detach ancestry rather than retain long chains forever. Copy-on-write makes branch creation cheap, but it does not make arbitrary lineage free.

## Point-in-time recovery is branch creation plus time lookup

The Pageserver indexes history by LSN, not wall-clock time. To create `investigation` immediately before `transfer-742`, Neon first needs an LSN corresponding to the chosen timestamp. [`find_lsn_for_timestamp`](../pageserver/src/pgdatadir_mapping.rs) searches timestamp information derived from commit WAL. The HTTP handler in [`pageserver/src/http/routes.rs`](../pageserver/src/http/routes.rs) can grant a short implicit lease on the returned LSN so GC cannot remove it in the gap between lookup and branch creation.

Time-to-LSN mapping has unavoidable edge cases. WAL positions measure bytes in a log, not elapsed time. During an idle interval, many timestamps have no unique corresponding record. A long transaction's commit timestamp describes when its effects become visible, not when its first row was modified. Clock and commit-timestamp anomalies are handled conservatively, but a timestamp request should be understood as selecting a consistent database boundary according to recorded commit history, not sampling a continuous physical clock.

PITR policy also defines availability, not magic recovery. If the requested time is older than both retained history and any protecting lease, branch creation correctly fails. Extending the configured interval afterward cannot restore deleted layers. The control plane should therefore resolve the timestamp, retain the returned LSN, and create the branch as one coordinated workflow.

Once created, a PITR branch is an ordinary timeline. It can run compute, receive new WAL, gain children, be archived, or be deleted subject to lineage rules. “Restore” does not mutate production; an operator may later choose to redirect an application to the recovered branch, but that is a control-plane decision outside the Pageserver's branch primitive.

## The hidden cost: retention obligations

A metadata-only child is cheap to create, but its branch point becomes a promise made by the parent. Parent GC scans active and offloaded children and records the LSNs they retain. Layers needed to reconstruct those points cannot be removed merely because they are outside the parent's own PITR window.

Current retention is conservative. The GC implementation notes that if a child later gains complete non-incremental images, the parent could in principle stop retaining some corresponding history, but it does not always exploit that fact. A large population of branches can therefore pin more parent data than the phrase “metadata-only” suggests. Copy-on-write defers copying; it does not repeal the cost of keeping the shared source alive.

This is why branch lifecycle matters. Deleting a timeline with children is rejected, because those children name it as an ancestor. Archiving follows hierarchy rules: an ancestor cannot be archived while unarchived descendants still depend on it, and an archived timeline cannot be the source of a new branch until activated. [`offload_timeline`](../pageserver/src/tenant/timeline/offload.rs) can replace an archived timeline's active in-memory state with lightweight `OffloadedTimeline` metadata while preserving enough lineage information for parent retention and later restoration.

Neon also has an explicit **detach ancestor** operation in [`detach_ancestor.rs`](../pageserver/src/tenant/timeline/detach_ancestor.rs). It prepares child-owned layers containing the history the child still needs, handles non-inherited tombstones, and then severs or reparents lineage under carefully ordered metadata updates. This is a materialization operation, not the same as detaching a tenant from a Pageserver. Its cost is the deferred side of cheap branching.

## Returning to `transfer-742`

The `investigation` branch lets Harbor Bank replay application logic against the database as it stood immediately before the suspicious transfer. The production branch continues accepting unrelated transfers, balance reads, and statement jobs. Shared pages remain shared as immutable ancestor history; only investigation writes create child versions.

The bank may also create `risk-model-test` from a chosen production point to rehearse a fraud-model schema migration and run risk analysis without modifying `main`. If either exercise uncovers a problem, Neon does not automatically merge the branches like a source-control system. PostgreSQL databases have transactions, constraints, sequences, and external side effects for which a generic page-level merge would be unsafe. Bank-approved application logic or an audited operational workflow must apply any corrective action. Branching supplies isolated history, not the domain rules that decide whether a transfer is valid, duplicate, reversible, or legally final.

The important mental model is therefore precise: a Neon branch is a durable timeline descriptor plus a retention relationship. Copy-on-write is implemented by key/LSN search across that relationship. PITR chooses the relationship's branch LSN from recorded time. The apparent instant copy is real at creation time, while its long-term space and lineage costs remain visible to maintenance.

## Source trail

- [`pageserver/src/tenant.rs`](../pageserver/src/tenant.rs) implements timeline creation, branch-point validation, durability waiting, GC branch-point discovery, and archive hierarchy checks.
- [`pageserver/src/tenant/metadata.rs`](../pageserver/src/tenant/metadata.rs) stores ancestor identity and branch LSN in `TimelineMetadata`.
- [`pageserver/src/tenant/timeline.rs`](../pageserver/src/tenant/timeline.rs) implements ancestor-aware reconstruction, readiness waiting, leases, and retention state.
- [`pageserver/src/pgdatadir_mapping.rs`](../pageserver/src/pgdatadir_mapping.rs) implements timestamp-to-LSN lookup.
- [`pageserver/src/tenant/timeline/offload.rs`](../pageserver/src/tenant/timeline/offload.rs) and [`detach_ancestor.rs`](../pageserver/src/tenant/timeline/detach_ancestor.rs) cover long-lived lineage lifecycle.
- [`test_runner/regress/test_branch_and_gc.py`](../test_runner/regress/test_branch_and_gc.py), [`test_pitr_gc.py`](../test_runner/regress/test_pitr_gc.py), and [`test_timeline_detach_ancestor.py`](../test_runner/regress/test_timeline_detach_ancestor.py) validate the critical interactions.

Next: [Chapter 12, “Maintenance, Retention, and Space.”](12-maintenance-retention-and-space.md)
