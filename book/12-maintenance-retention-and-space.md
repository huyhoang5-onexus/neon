# 12. Maintenance, Retention, and Space

Harbor Bank's accounts and transfers tables are hot during business hours. Each posted transfer changes account balances and appends a ledger row, so the Pageserver continually creates recent history for keys such as the page containing `acct-1001`. Nightly reconciliation, statement generation, and fraud analysis add broad reads after the foreground burst. If nothing reorganized or removed that history, reads would search an ever-growing stack of files, safekeeper WAL would accumulate, and the object-store bill would grow without bound.

Calling all corrective work “compaction” hides both the performance model and the safety model. Neon performs four distinct operations:

```text
freeze + flush        volatile versions -> durable L0 file
ordinary compaction   live layers        -> better-shaped live layers
whole-layer GC        wholly obsolete file -> unlinked file
GC compaction         mixed live/obsolete contents -> rewritten live contents
```

Only the first operation advances local durability. Ordinary compaction must preserve all observable versions. GC changes which historical reads are legal. GC compaction combines rewriting with retention decisions. Understanding which operation is running is essential when diagnosing space, latency, or recovery behavior.

## From an open layer to local durability

WAL ingestion appends to an open ephemeral layer. [`TimelineWriter`](../pageserver/src/tenant/timeline.rs) decides when to roll that layer based on checkpoint distance and time. Rolling occurs at an LSN boundary: the open layer receives an exclusive end, becomes frozen, and a later layer can accept newer WAL.

The timeline's `flush_loop` consumes frozen layers in order. [`flush_frozen_layer`](../pageserver/src/tenant/timeline.rs) writes a normal frozen layer as an immutable L0 delta, synchronizes the local file, replaces the ephemeral layer in the coherent layer map/file manager, advances `disk_consistent_lsn`, and schedules layer and metadata uploads. The initdb path is special and can generate images.

This operation is often called a checkpoint, but it is not PostgreSQL's conventional checkpoint that writes dirty shared buffers into relation files. The Pageserver is checkpointing its own version repository. PostgreSQL WAL remains the input; an immutable layer plus timeline metadata becomes the local restart boundary.

Current source defaults in [`libs/pageserver_api/src/config.rs`](../libs/pageserver_api/src/config.rs) set checkpoint distance to 256 MiB and checkpoint timeout to ten minutes. Distance roughly determines ordinary L0 file size, but an early shutdown, sparse shard, time-based roll, or other boundary can produce a smaller file. These values are repository defaults, not promises about Neon service configuration; tenant and deployment settings can override them.

## Ordinary compaction controls read amplification

Every L0 delta declares the full key range, so a reader looking for one account page may need to consider every recent L0 layer. Sustained ingest can create such layers faster than a cold read should search or download them. L0 compaction takes a bottom-most group of overlapping L0 files, merge-sorts their `(key, LSN)` entries, and writes key-partitioned L1 deltas near a target size.

The default compaction algorithm in current code is still **Legacy**. Its high-level path is [`Timeline::compact_legacy`](../pageserver/src/tenant/timeline/compaction.rs), with `compact_level0` and `compact_level0_phase1` handling L0-to-L1 work. It first prioritizes L0, then calculates key partitions, tries to align partitions with existing images and relation boundaries, and considers new image layers. Current defaults include a threshold of ten L0 layers and a 20-second background period. Legacy L0 output takes its target file size from the checkpoint distance, 256 MiB by default. A separate 128 MiB `compaction_target_size` influences key repartitioning and image work; it is not the ordinary default L0 size. All are repository defaults that deployments may override.

A newer generic tiered executor exists in [`pageserver/compaction/src/compact_tiered.rs`](../pageserver/compaction/src/compact_tiered.rs) and [`interface.rs`](../pageserver/compaction/src/interface.rs). Its presence should not be translated into “all Pageservers use tiered compaction by default.” Algorithm selection and feature rollout are operational choices, and the checked-in default remains Legacy.

Compaction publishes new immutable files rather than modifying old ones. During the operation, readers can continue using old layer handles. When outputs are ready, the layer map is updated as a batch and remote publication later makes the same replacement durable. Compaction may be interrupted and retried; it is allowed to duplicate work, but not to expose half of a replacement set.

The key claim is semantic equivalence. If account page `K_account` was reconstructible at LSNs `L1`, `L2`, and `L3` before ordinary compaction, it must remain reconstructible at those LSNs afterward, subject only to an independent GC cutoff. Repartitioning by key or merging deltas changes file shape, not database history.

## Image creation shortens reconstruction

L1 delta organization reduces how many irrelevant files a read searches, but a frequently updated page can still require many relevant WAL records. [`create_image_layers`](../pageserver/src/tenant/timeline.rs) materializes key partitions at a chosen LSN and writes new image layers when overlapping delta history passes policy thresholds.

An image lets future reads stop walking backward. It also creates a proof boundary for GC: once a newer image completely covers an old layer's key range, older history can potentially be removed. The implementation is careful to avoid coverage holes between adjacent image partitions. A tiny gap would prevent GC from proving that a broader delta layer is replaceable.

Current code defaults the image-creation threshold to three overlapping delta layers, but it also includes distance, timing, L0-priority, preemption, and large-timeline considerations. “Every third delta produces an image” is therefore not an accurate rule. Image creation is maintenance work competing for I/O, memory, and reconstruction capacity.

For the bank workload, a new image of the hot account range may materialize the result of thousands of debits, credits, and ledger inserts. This does not erase the older deltas immediately. A seven-day PITR policy, `investigation`, or `risk-model-test` may still require them.

## Backpressure closes the maintenance loop

If ingest produces L0 faster than compaction consumes it, simply allowing the stack to grow would transfer a write-side overload into unbounded read amplification. The flush loop watches the L0 count. At configured thresholds it can delay subsequent flushes or stall them until compaction catches up. Ephemeral-layer rolling waits for flush completion, so the pressure propagates backward into WAL ingestion and eventually compute.

This is separate from safekeeper quorum commit. A normal commit becomes durable at the quorum, but downstream lag thresholds and finite buffers can intentionally slow later writers. The architecture decouples the fast path; it does not permit every downstream queue to grow forever.

Compaction failures need restraint too. A corrupt layer, failing disk, or object-store outage could cause an expensive job to fail repeatedly and monopolize background resources. Each tenant shard has a [`CircuitBreaker`](../pageserver/src/tenant.rs) configured in current code to trip after five repeated failures and back off for 24 hours. A tripped breaker is not a repair. It prevents a hot failure loop and creates an operational alert while compaction debt and read cost continue to grow.

The broad compaction narrative in [`docs/pageserver-compaction.md`](../docs/pageserver-compaction.md) is useful, but exact defaults should come from code. For example, prose and source can diverge as tuning changes.

## Retention begins with two different cutoffs

Garbage collection must first decide which history policy allows it to forget. A **space horizon** is expressed as an LSN distance behind recent history. Despite its name, this is not a byte quota for layer files and not a wall-clock duration. LSN advances roughly with WAL bytes, so a 64 MiB default horizon retains far less time on a busy database than on an idle one.

A **PITR interval** is wall-clock policy. Shard zero maps the target timestamp to an LSN using commit-timestamp data in [`find_gc_time_cutoff`](../pageserver/src/tenant/timeline.rs). Other shards cannot perform that lookup independently because shard zero owns the required transaction-status data; they learn a safe cutoff from shard zero's remote index.

Current [`find_gc_cutoffs`](../pageserver/src/tenant/timeline.rs) has more specific semantics than “always take the more conservative of time and space.” When a nonzero PITR interval is configured and timestamp lookup succeeds, the time cutoff is authoritative. If that lookup fails, the code conservatively holds the time cutoff at the already-applied position rather than risking excess deletion. When time-based PITR is disabled, a default time lookup still caps size-horizon retention so an idle database does not retain history forever merely because its LSN stopped advancing.

These details explain two operational surprises. Increasing PITR cannot move the applied cutoff backward or restore deleted data. Conversely, timestamp-data trouble can stop GC and increase space even when the configured horizon suggests deletion should proceed.

## A cutoff is necessary but not sufficient

`TenantShard::gc_iteration_internal` refreshes every timeline's GC information before deleting anything. It scans active and offloaded children to collect branch points. Each timeline also tracks exact LSN leases and a standby horizon. A migration or detach operation can place an explicit GC block, and location state can prohibit deletion altogether.

[`Timeline::gc_timeline`](../pageserver/src/tenant/timeline.rs) advances the applied cutoff with a versioned, reader-aware guard. A read that began under the old cutoff keeps that older view valid, like a checked-out catalog edition that cannot be discarded until it is returned. Deletion waits for those readers; new reads and branch creation use the new boundary. The implementation shares immutable state rather than copying a whole catalog, and the cutoff only moves forward.

For each historic layer, whole-layer GC then asks whether all of these are true: the layer is older than the applicable space and time boundaries; no child branch point needs it; no valid lease needs it; standby protection does not hold the boundary back; and a later image covers the layer's complete key range. The last condition prevents this failure:

```text
image at L100  -> delta L100..L300 -> request at L250
GC cutoff L260

Deleting the image merely because it is older than L260 would strand
the live delta, which still needs that base for the L250 reconstruction.
```

Branch and lease retention is intentionally conservative. Current code uses the maximum retained branch point in a way that can keep parent layers even after a child has accumulated complete images of its own. That behavior spends space to avoid an unsafe proof about long ancestry chains.

Standby feedback can also hold GC behind a replica's apply position, but only within a guarded lag range; an extremely stale standby is not permitted to pin arbitrary history forever. Static or historical computes should use LSN leases rather than relying on accidental lag.

Before unlinking selected layers, GC persists the advanced cutoff and schedules an index update. Chapter 13 explains the remote order. The local rule is already clear: the system must first make reads below the new boundary illegal, wait out readers that were entitled to those versions, and only then remove physical evidence.

## Why whole-layer GC leaves garbage behind

A layer can contain old versions of `K_account` that are outside retention and newer versions of other keys that remain live. Whole-layer GC cannot delete the file. Over time, obsolete entries become trapped inside mixed layers, so logical retention advances without proportional physical-space reduction.

Bottom-most, or GC, compaction addresses this mismatch. [`compact_with_gc`](../pageserver/src/tenant/timeline/compaction.rs) reads layers below or crossing the GC watermark, materializes images at the retained boundary, discards deltas below it, and rewrites live deltas above it. Its progress is represented by persistent `GcCompactionState`, allowing work to resume coherently with the remote index.

The current automatic GC-compaction machinery is enabled by default in configuration, but its eligibility is constrained. For example, automatic triggering currently skips child timelines, and some metadata-range work remains limited. The safe textbook statement is that Neon has a bottom-most rewrite path to reclaim obsolete contents that file-level GC cannot reach—not that every retained byte is immediately and universally compacted.

## Maintenance is policy made physical

After seven days, suppose Harbor Bank's investigators have preserved their audit evidence elsewhere, `investigation` is deleted through an approved workflow, all relevant leases expire, and no replica lags there. GC can advance beyond `transfer-742`. A later image covers the account range, so whole old layers can be unlinked. Mixed layers may wait for GC compaction. Object deletion occurs only after a new authoritative index stops referencing them.

The delay is not necessarily a leak. Retention permission, file coverage, background scheduling, and remote publication all have to agree before bytes disappear. Metrics should therefore distinguish logical cutoff, layers selected, resident physical size, remote physical size, L0 count, and compaction debt. One “database size” number cannot explain the pipeline.

Neon's maintenance design follows directly from immutable temporal storage. Foreground writes stay append-heavy; background jobs pay to reorganize history; policy decides what history remains legal; and catalog ordering makes deletion recoverable. The operations are separate because their failure consequences are separate.

## Source trail

- [`pageserver/src/tenant/timeline.rs`](../pageserver/src/tenant/timeline.rs) implements rolling, flush, image creation, cutoff calculation, reader fencing, and whole-layer GC.
- [`pageserver/src/tenant/timeline/compaction.rs`](../pageserver/src/tenant/timeline/compaction.rs) implements Legacy L0/L1 compaction and bottom-most GC compaction.
- [`pageserver/compaction/src/compact_tiered.rs`](../pageserver/compaction/src/compact_tiered.rs) contains the newer tiered framework.
- [`libs/pageserver_api/src/config.rs`](../libs/pageserver_api/src/config.rs) is authoritative for checked-in defaults.
- [`pageserver/src/tenant.rs`](../pageserver/src/tenant.rs) coordinates branch-point retention, GC blocks, background scheduling, and the compaction circuit breaker.
- [`test_runner/regress/test_compaction.py`](../test_runner/regress/test_compaction.py), [`test_gc_aggressive.py`](../test_runner/regress/test_gc_aggressive.py), and [`test_timeline_gc_blocking.py`](../test_runner/regress/test_timeline_gc_blocking.py) exercise maintenance safety.

Next: [Chapter 13, “Object Storage and Crash Consistency.”](13-object-storage-and-crash-consistency.md)
