# DRO Memory Growth

Long-running DROs can exhibit memory growth that exceeds the configured
`max-queue` limits.

<!-- mdtoc-start -->
&bull; [DRO Memory Growth](#dro-memory-growth)  
&nbsp;&nbsp;&nbsp;&nbsp;&bull; [Introduction](#introduction)  
&nbsp;&nbsp;&nbsp;&nbsp;&bull; [Bounded vs. Unbounded Memory Consumers](#bounded-vs-unbounded-memory-consumers)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&bull; [Bounded Consumers](#bounded-consumers)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&bull; [Unbounded or Uncapped Consumers](#unbounded-or-uncapped-consumers)  
&nbsp;&nbsp;&nbsp;&nbsp;&bull; [Why Memory Stays Elevated After a Burst](#why-memory-stays-elevated-after-a-burst)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&bull; [How glibc Retains Freed Memory](#how-glibc-retains-freed-memory)  
&nbsp;&nbsp;&nbsp;&nbsp;&bull; [Reducing Memory Growth](#reducing-memory-growth)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&bull; [1. Enable Peer Batching (Most Impactful for WAN Links)](#1-enable-peer-batching-most-impactful-for-wan-links)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&bull; [2. Right-Size max-queue](#2-right-size-max-queue)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&bull; [3. Tune glibc's Memory Return Behavior](#3-tune-glibcs-memory-return-behavior)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&bull; [4. Consider an Alternative Allocator](#4-consider-an-alternative-allocator)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&bull; [5. Monitor and Baseline](#5-monitor-and-baseline)  
&nbsp;&nbsp;&nbsp;&nbsp;&bull; [Diagnosing a Memory Growth Incident](#diagnosing-a-memory-growth-incident)  
&nbsp;&nbsp;&nbsp;&nbsp;&bull; [References](#references)  
<!-- TOC created by './mdtoc.pl kb/dro-memory-growth.md' (see https://github.com/fordsfords/mdtoc) -->
<!-- mdtoc-end -->

## Introduction

This article explains where DRO memory is consumed, why the process
footprint can remain elevated after a burst subsides, and what
operators can do about it.

This article covers the DRO daemon process (`tnwgd`) specifically.
For general UM library monitoring guidance, see
[[Monitoring Notes]].
For DRO daemon statistics and dashboards, see
[[DRO Monitoring Dashboards]].


## Bounded vs. Unbounded Memory Consumers

The DRO has several internal memory consumers.
Most are bounded by configuration, but the configured limits track
**application data only** and do not include per-message overhead
structures.
The actual memory footprint is always higher than the configured
limits suggest.

### Bounded Consumers

These grow during bursts but are limited by configuration:

| Consumer | Configured limit | What it counts | What it does NOT count |
|----------|-----------------|----------------|----------------------|
| Portal data queue | `<max-queue>` (default 1,000,000 bytes) | Wire payload length of each message | Queue-entry wrapper (~16 bytes), retained message object (~760-800 bytes on 64-bit Linux with inline topic name and source identifier buffers), queue node overhead, allocator metadata |
| Peer UIM queue | `<uim-max-queue>` (default: 10% of `<max-queue>`) | UIM message bytes | Same per-message overhead as the data queue |
| Proxy source transmission windows | LBT-RM/LBT-RU transport window size | Application data in the retransmit window | Per-message overhead structures. For very small messages, many more messages fit in the window, so the overhead ratio is higher. The number of windows is multiplied by the number of UDP-based transport sessions the DRO creates. |
| Proxy receiver buffers | Receive buffer size per transport session | — | Transport loss map per UDP-based transport session. Note that the DRO does not use an order map since it forwards fragments as they arrive without reassembly. |
| Context-level queues | Per-resource queue depth | — | Driven by rate of enqueue vs. rate of delivery for each resource |

**The overhead multiplier depends on message size.**
For a 100-byte payload, the per-message overhead on the data queue
(~800 bytes of internal structures) is roughly 8x the payload.
For a 1,000-byte payload, the overhead is roughly 1.8x.
Market data messages (typically 50-500 bytes) fall in the 2-8x range.

A `<max-queue>` of 500 MB with an average 200-byte message
therefore consumes approximately 2 GB of actual memory when the
queue is full — not 500 MB.

### Unbounded or Uncapped Consumers

| Consumer | Versions affected | Notes |
|----------|------------------|-------|
| Endpoint portal UIM queue | Before UM 6.18 | Prior to 6.18, UIM messages on endpoint portals were queued without a size limit. If incoming UIM rate exceeded forwarding bandwidth for an extended period, the queue could grow until the OS killed the process (OOM). Fixed in UM 6.18. Note that **peer portals** have always bounded their UIM queue via `<uim-max-queue>` (default: 10% of `<max-queue>`). The 6.18 fix extends similar bounding to endpoint portals. |
| Topic resolution (TR) cache | All current versions | The TR cache retains entries for sources that have exited without issuing final advertisements. These entries accumulate for the lifetime of the process. In environments with frequent source churn (publishers restarting, proxy sources cycling), this produces slow monotonic growth. An enhancement to bound this cache is planned. |


## Why Memory Stays Elevated After a Burst

All of the bounded consumers listed above are expected to expand
during bursts (end-of-day processing, high-volatility market events,
WAN congestion episodes, retry storms) and are expected to persist
at an elevated memory footprint afterward.

This is not a memory leak.
A leak is where the program loses all references to an allocation and
never frees it.
In this case, the DRO correctly frees the memory when queues drain,
proxy sources are deleted, or transport sessions are torn down.
However, the standard glibc memory allocator (`ptmalloc2`) often does
not return freed memory to the operating system.

### How glibc Retains Freed Memory

glibc's allocator manages memory in per-thread pools called
**arenas**.
By default, glibc creates up to `8 × number_of_cores` arenas.
On a 16-core machine, that can mean up to 128 independent memory
pools, each with its own free list.

When the DRO frees a message buffer, the memory goes onto that
arena's free list.
The operating system still considers those pages as part of the
process's resident set (RSS), even though the DRO is no longer using
them.
glibc can only shrink the heap by releasing free space at the
**top** of the `brk` heap.
If even one small allocation sits at the top, everything below it
remains mapped — regardless of how much free space exists below.

This produces the characteristic pattern:

- **During a burst:** `uordblks` (allocated bytes) rises as queues fill.
- **After the burst:** `uordblks` drops as queues drain, but `arena`
  (total heap pool) stays at the high-water mark.
- **The gap** `arena - uordblks` = freed-but-not-returned memory
  (fragmentation).
- **Only a restart** releases all pages, because the process exits and
  the OS unmaps everything.

The DRO's web monitor and daemon stats expose the `mallinfo` fields
(`arena`, `uordblks`, `fordblks`, etc.) for diagnosing this.
See [[DRO Monitoring Dashboards]],
Dashboard 2 — Memory Health.

**32-bit overflow caveat:**
The DRO currently uses glibc's `mallinfo()` call, which returns
32-bit signed integers.
Values wrap at approximately 2 GB.
If the DRO's arena exceeds 2 GB, the reported `mallinfo` values
will be incorrect (wrapped or negative).
For DROs with memory footprints above 2 GB, use OS-level tools
instead:

- `/proc/<pid>/status` → `VmRSS` (resident set size)
- `/proc/<pid>/smaps_rollup` (detailed RSS + PSS + swap)
- `pmap -x <pid>` (per-mapping breakdown)

The `mallinfo` page is still useful when values are under 2 GB —
for example, early in a congestion episode or on a lightly loaded
DRO — particularly for checking the ratio of allocated
(`uordblks`) to total arena.


## Reducing Memory Growth

### 1. Enable Peer Batching (Most Impactful for WAN Links)

The DRO's peer portal batching coalesces multiple messages into a
single send operation.
Without batching (`<min-length>` set to 1), every message is queued
and sent individually — maximizing the number of allocations, the
per-message overhead ratio, and the resulting fragmentation.

```xml
<peer>
  <smart-batch>1</smart-batch>
  <batching>
    <min-length>4096</min-length>
  </batching>
</peer>
```

The product documentation notes that large `<min-length>` values
"will not produce significant latency outliers" when combined with
`<smart-batch>`.
Smart batching flushes the buffer when no more messages are waiting,
so latency only increases when multiple messages arrive
back-to-back.

`<smart-batch>` can also be set on **endpoint** portals, where it
controls flushing of LBM implicit batching on the endpoint's proxy
sources.
Enabling it on endpoints primarily reduces forwarding latency (proxy
source buffers are flushed promptly after each receive batch) rather
than reducing memory growth directly — the memory growth issue is
typically on the peer portal's forwarding queue, not the endpoint's
LBM batching buffers.
For best results, enable `<smart-batch>` on both endpoint and peer
portals.

### 2. Right-Size max-queue

A large `<max-queue>` allows more messages to be queued before
drops begin.
However, because the actual memory is a multiple of the configured
value (see the overhead table above), a very large `<max-queue>` can
consume much more memory than expected.

Consider whether dropping messages earlier (a smaller queue) is
preferable to a larger memory footprint.
The DRO logs "dropping data due to high volume" when it drops, so
the trade-off is visible in the log.

### 3. Tune glibc's Memory Return Behavior

glibc provides environment variables that control how aggressively
it returns freed memory to the OS.
These must be set before starting `tnwgd`.

**`MALLOC_TRIM_THRESHOLD_`** controls how much free space at the top
of the heap triggers a release back to the OS.

- The historical default is 128 KB (131072 bytes).
- However, if the variable is not set, glibc **dynamically adjusts**
  the threshold upward based on the application's allocation pattern.
  It can grow to several megabytes to avoid excessive system calls.
- **Important:** Setting this variable to *any* value disables the
  dynamic adjustment and fixes the threshold.
- A lower value reclaims memory more aggressively but costs more CPU
  (more `brk`/`madvise` system calls).

| Goal | Value | Trade-off |
|------|-------|-----------|
| Aggressive reclaim | 131072 (128 KB) | Fastest memory return; may cause CPU overhead under sustained high throughput |
| Balanced | 262144 (256 KB) | Good middle ground for most deployments |
| Conservative | 524288 (512 KB) | Minimal CPU impact; slower memory return |

**`MALLOC_ARENA_MAX`** limits the number of per-thread memory pools.

- Reducing this from the default (8 × cores) concentrates allocations
  into fewer arenas, which reduces fragmentation.
- The trade-off is increased lock contention between threads.
- For a DRO (which runs a small number of threads per portal), values
  of 2-4 are reasonable.

Example:

```
export MALLOC_TRIM_THRESHOLD_=131072
export MALLOC_ARENA_MAX=4
```

**Test in a non-production environment first** to verify that the
CPU trade-off is acceptable under your traffic profile.

### 4. Consider an Alternative Allocator

`jemalloc` and `tcmalloc` handle multi-threaded allocation patterns
and memory return more efficiently than glibc's default allocator.
They use size-class slabs with per-page return
(`madvise(MADV_DONTNEED)`), which handles the DRO's
burst-and-drain allocation pattern well.

An alternative allocator can be loaded via `LD_PRELOAD` without
rebuilding the DRO:

```
export LD_PRELOAD=/path/to/libjemalloc.so
```

This has not been formally qualified by UM Engineering for all DRO
versions.
Validate in a test environment with representative traffic before
production use.

### 5. Monitor and Baseline

Use the DRO's `mallinfo` statistics (or OS-level tools for footprints
above 2 GB) to establish a baseline and detect growth:

- **During normal operation:** record `arena` and `uordblks`
  (or `VmRSS` from `/proc/<pid>/status`).
- **During a burst:** watch `uordblks` (or `VmRSS`) rise.
- **After the burst:** if `uordblks` returns to baseline but `arena`
  stays elevated, the gap is glibc fragmentation (freed but not
  returned).
- **If `uordblks` does not return to baseline,** investigate
  whether a DRO queue or cache is retaining data.

See [[DRO Monitoring Dashboards]],
Dashboard 2 — Memory Health, for the full set of `mallinfo` metrics
and alerting guidance.


## Diagnosing a Memory Growth Incident

When investigating a DRO with elevated RSS, collect the following:

1. **Memory statistics** — either the GNU malloc info page from the
   DRO web monitor (the `mallinfo` page), or if the footprint exceeds
   2 GB, use `/proc/<pid>/status` (`VmRSS`) and
   `/proc/<pid>/smaps_rollup` instead (see the 32-bit overflow
   caveat above). Capture during the episode and again after queues
   have drained.
2. **Portal statistics:** `dataBytesEnqueued`,
   `dataBytesEnqueuedMax`, `proxySources` — to show how much of
   `<max-queue>` was actually used and how many proxy sources were
   active.
3. **Typical message payload size** — this determines the overhead
   multiplier and the actual memory per unit of `<max-queue>`.
4. **DRO log** — look for the `Gwd-6945-1` / `Gwd-6945-2` /
   `Gwd-6945-3` sequence (began enqueueing / dropping / completed
   flushing) and `Gwd-10434-1` (removed enqueued messages due to
   proxy source delete).
5. **Host memory chart** — RSS or "Used (Other)" over days,
   correlated with the DRO log timestamps.


## References

- [[DRO Monitoring Dashboards]] —
  Dashboard 2 (Memory Health) covers mallinfo metrics and alerting.
- [[Monitoring Notes]] — General UM library
  monitoring.
- [[Configuring UDP-Based Transports]] —
  Transport buffer sizing.
