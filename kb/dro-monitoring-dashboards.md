# DRO Monitoring Dashboards

Organizing DRO daemon statistics into dashboards for health monitoring, with alerting guidance.

<!-- mdtoc-start -->
&bull; [DRO Monitoring Dashboards](#dro-monitoring-dashboards)  
&nbsp;&nbsp;&nbsp;&nbsp;&bull; [Introduction](#introduction)  
&nbsp;&nbsp;&nbsp;&nbsp;&bull; [Dashboard 1 — Topology and Connectivity](#dashboard-1--topology-and-connectivity)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&bull; [Recalculation Monitoring](#recalculation-monitoring)  
&nbsp;&nbsp;&nbsp;&nbsp;&bull; [Dashboard 2 — Memory Health](#dashboard-2--memory-health)  
&nbsp;&nbsp;&nbsp;&nbsp;&bull; [Dashboard 3 — Transport Loss and Recovery](#dashboard-3--transport-loss-and-recovery)  
&nbsp;&nbsp;&nbsp;&nbsp;&bull; [Dashboard 4 — Queue and Backpressure](#dashboard-4--queue-and-backpressure)  
&nbsp;&nbsp;&nbsp;&nbsp;&bull; [Dashboard 5 — Proxy Source and Receiver Inventory](#dashboard-5--proxy-source-and-receiver-inventory)  
&nbsp;&nbsp;&nbsp;&nbsp;&bull; [Gauge vs Counter Reference](#gauge-vs-counter-reference)  
&nbsp;&nbsp;&nbsp;&nbsp;&bull; [Additional Recommended Metrics](#additional-recommended-metrics)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&bull; [Priority 1 — High Impact](#priority-1--high-impact)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&bull; [Priority 2 — Recommended](#priority-2--recommended)  
&nbsp;&nbsp;&nbsp;&nbsp;&bull; [References](#references)  
<!-- TOC created by './mdtoc.pl kb/dro-monitoring-dashboards.md' (see https://github.com/fordsfords/mdtoc) -->
<!-- mdtoc-end -->

## Introduction

It is
[important to the health and stability of a UM network to monitor the operation of DROs](https://ultramessaging.github.io/currdoc/doc/Gateway/html1/index.html#dromonitoring).
This article organizes the DRO daemon statistics into five dashboards
with concrete alerting guidance.

The DRO publishes two categories of monitoring data:

* **UM library statistics** (context, transport, event queue) — these follow the
same guidance as application-level library stats.
See [[Monitoring Notes]] for details.

* **Daemon statistics** — information specific to the DRO:
topology, memory, portal forwarding, proxy sources and receivers.
These are a superset of the information presented on the
[DRO Web Monitor](https://ultramessaging.github.io/currdoc/doc/Gateway/html1/index.html#umrouterwebmonitor).
The protobuf message definitions in `dro_mon.proto` are the definitive
field reference for daemon stats.

The daemon stats are enabled by setting `<format-module module="pb"/>` in the
DRO's `<monitor>` configuration element.
See [DRO Monitoring](https://ultramessaging.github.io/currdoc/doc/Gateway/html1/index.html#dromonitoring)
for setup details and the
[lbmmon.c](https://ultramessaging.github.io/currdoc/doc/example/lbmmon.c)
example for a collector.

This article focuses on daemon stats.
The examples use Prometheus/PromQL conventions, but the
dashboard structure and alerting guidance apply regardless of
your monitoring stack.

**Important:** Retain all raw stats unfiltered.
Metrics that look uninteresting during normal operation can be
critical during triage.
DRO logs, application logs, OS stats, and UM library stats
may all be needed together to diagnose a particular issue.
Dashboards are for visualization and alerting — they should not
drive decisions about what to collect.

**Topology note:** The recommendations below do not assume a specific
DRO topology.
If your deployment does not use peer portals
(for example, if DROs are bridged via shared TRDs with unicast UDP
transports rather than dedicated peer links), then peer-portal-specific
metrics (unicast queue stats, peer RTT, peer batching) will not
populate.
Those panels can be omitted or left empty.

## Dashboard 1 — Topology and Connectivity

At-a-glance view of the DRO network's structural health.
Changes here typically precede forwarding problems elsewhere.

| Metric | Type | Normal State | Alert Condition |
|--------|------|--------------|-----------------|
| gatewayCount | Gauge | Stable count matching deployment | Change = DRO joined or left the network |
| trdCount | Gauge | Stable count matching deployment | Change = TRD discovered or lost |
| graphVersion | Counter | Slow increments | Rapid increments = topology instability (flapping) |
| topologySignature | Gauge (identity) | Identical across all DROs | Mismatch between DROs = routing inconsistency |
| lastActivitySec / lastActivityUsec | Gauge | Low (seconds since last peer activity) | Growing stale (> 2x keepalive interval) = peer unreachable |

**Note on topologySignature:**
This is an opaque identifier (a hash), not a measurement.
The numeric value is meaningless to graph — do not apply `rate()` or
`avg_over_time()`.
The only useful operations are cross-DRO comparison (all DROs should
report the same value) and change detection
(`changes(topologySignature[5m])`).
If your monitoring stack supports it, consider exposing the signature as
a label on an info metric rather than as a numeric gauge.

### Recalculation Monitoring

The recalc metrics carry two independent signals:
**how long** each recalculation takes (cost) and
**how often** recalculations occur (stability).
A duration gauge alone cannot tell you whether recalcs are firing
constantly.

**Three recalc durations** exist in `dro_mon.proto` at two scopes:

| # | Protobuf path | Scope | What it measures |
|---|---------------|-------|------------------|
| 1 | `Stats.Local.recalc_duration_{sec,usec}` | Global (whole DRO) | Route/topology graph recalculation |
| 2 | `Stats.Portal.recalc_duration_{sec,usec}` | Per-portal | Interest recalculation for this portal |
| 3 | `Stats.Portal.proxy_rec_recalc_duration_{sec,usec}` | Per-portal | Proxy receiver create/maintain/destroy for this portal |

The global route recalc (#1) is the most important for frequency
detection — it fires on every topology recalculation, not just
per-portal interest changes.

**Units and composition:**
Each recalc duration is a two-field pair (`_sec` + `_usec`),
like C's `struct timeval`.
The `_usec` field is the sub-second fractional part,
not the total duration in microseconds.
Example: `recalc_duration_sec = 2`, `recalc_duration_usec = 300000`
means 2.3 seconds total.
If your exporter only exports the `_usec` component, the value wraps
at 1,000,000 and any recalc longer than 1 second will appear
misleadingly small.
Combine both: `recalc_duration_sec * 1000000 + recalc_duration_usec`.

**Per-portal scope:**
Recalcs #2 and #3 are per-portal.
If your exporter does not carry a portal label, you are seeing
one portal's value.
Per-portal labels are especially valuable here — they tell you
*which* portal is recalculating.

**Deriving recalc frequency:**
The DRO daemon stats do not expose a dedicated recalc counter.
Two proxies:

| Derived Metric | Query | What it tells you |
|----------------|-------|-------------------|
| Topology recalc rate | `rate(graphVersion[5m])` | How often recalcs change the graph. Misses recalcs that converge to the same result. |
| Recalc event rate | `changes(recalcDurationUsec[5m])` | How many times the duration gauge updated — a proxy for total recalc events. Undercounts consecutive recalcs with identical duration. |

Alert on sustained high values in either: a DRO that is constantly
recalculating is spending CPU on topology churn instead of forwarding
data.

## Dashboard 2 — Memory Health

Trend analysis to detect memory leaks or unbounded growth.
Memory trend alerting is especially important for long-running DROs.

**Note on glibc:**
The six mallocInfo fields come from glibc's `mallinfo()` / `mallinfo2()`
call.
If the DRO is linked against jemalloc (or another allocator), these
fields may report zeros or reflect a compatibility shim that is not
meaningful.
These metrics assume a standard glibc-linked UM build.

| Metric | Type | Normal State | Alert Condition |
|--------|------|--------------|-----------------|
| arena | Gauge | Stable or bounded growth | Monotonic growth over hours/days = investigate |
| uordblks | Gauge | Stable | Monotonic growth = allocated memory not being freed |
| fordblks | Gauge | Non-zero | Approaching 0 = memory exhaustion risk |
| hblkhd | Gauge | Stable | Growth = large allocations moving to mmap |
| ordblks | Gauge | Varies | Extreme fragmentation (high ordblks + low fordblks) |
| hblks | Gauge | Stable | — |

Key derived metrics:

| Derived Metric | Formula | Alert |
|----------------|---------|-------|
| Memory utilization ratio | uordblks / arena | Sustained > 90% = investigate |
| Hourly growth rate | delta(uordblks[1h]) | Consistently positive over 24h = potential leak |

**A common growth pattern:**
Long-running DROs can accumulate topic resolution cache entries from
publishers that exit without issuing final advertisements.
These entries are retained for the lifetime of the process.
Watch for monotonic `uordblks` growth over days in environments where
publishers cycle frequently.

## Dashboard 3 — Transport Loss and Recovery

Detect packet loss, NAK storms, and unrecoverable data loss on the
DRO's receiver-side transports.

| Metric | Type | Normal State | Alert Condition |
|--------|------|--------------|-----------------|
| lost | Counter | 0 or low rate | rate() above your environment's baseline |
| naksSent | Counter | 0 or low rate | High rate = NAK storm potential |
| nakPcktsSent | Counter | Low | Correlate with naksSent for packet-level view |
| unrecoveredTmo | Counter | 0 | Any non-zero = investigate immediately (data lost to timeout) |
| unrecoveredTxw | Counter | 0 | Any non-zero = investigate immediately (data lost, transmit window exceeded) |
| ncfsRxDelay | Counter | 0 | Non-zero = source delaying retransmit (may self-resolve) |
| ncfsShed | Counter | 0 | Non-zero = source shedding NAKs (source is overloaded) |
| ncfsIgnored | Counter | 0 | Non-zero = source ignoring NAKs |
| ncfsUnknown | Counter | 0 | Non-zero = unexpected NCF type (unusual) |
| duplicateData | Counter | Low | High rate = retransmit storm or network path duplication |

**All transport stats above are cumulative counters.**
They increase monotonically over the lifetime of the DRO process and
reset to zero on restart.

* Always use `rate()` or `increase()` to convert them to per-second
rates or per-interval counts.
The raw counter value is not meaningful to graph directly.
* `rate()` automatically handles counter resets from DRO restarts.
* Alert conditions like "unrecoveredTmo > 0" mean
`increase(unrecoveredTmo[scrape_interval]) > 0` — any new unrecovered
datagrams since the last scrape.

**Alert hierarchy:**

| Priority | Condition | Meaning |
|----------|-----------|---------|
| Highest | unrecoveredTmo > 0 OR unrecoveredTxw > 0 | Data permanently lost at this transport layer |
| Highest | ncfsShed > 0 | Upstream source is overloaded and refusing repairs |
| Warning | rate(lost) or rate(naksSent) above baseline | Loss occurring but may be recovered via retransmission |
| Info | duplicateData growing | Not harmful but indicates inefficiency |

**A note on severity calibration:**
The "highest" items represent genuine data loss at the transport layer.
Whether that warrants a page-worthy alert or an
investigate-next-business-day response depends on your application's
tolerance and whether higher-layer recovery (e.g.,
[OTR](https://ultramessaging.github.io/currdoc/doc/Design/umfeatures.html#offtransportrecoveryotr))
can compensate.
Calibrate alert severity to your SLAs.

## Dashboard 4 — Queue and Backpressure

Detect forwarding congestion.
The queue metrics are the DRO's backpressure indicators — when data
cannot be forwarded fast enough, it queues here before being dropped.

**Important:**
`dataBytesEnqueued` is a forwarding-path backpressure gauge, not a
memory metric.
Zero is its normal state.
Sustained non-zero means a downstream peer or endpoint portal cannot
keep up.

| Metric | Type | Normal State | Alert Condition |
|--------|------|--------------|-----------------|
| dataBytesEnqueued | Gauge | 0 | Sustained non-zero = endpoint forwarding congested |
| dataBytesEnqueuedMax | Gauge | Low | High-water mark trending up = recurring congestion |
| dataBytesEnqueuedLimit | Gauge (config) | Fixed | Reference line for utilization calculation |
| unicastMsgBytesEnqueued | Gauge | 0 | Sustained non-zero = peer link congested (peer portals only) |
| unicastMsgBytesEnqueuedMax | Gauge | Low | High-water mark (peer portals only) |
| unicastMsgBytesEnqueuedLimit | Gauge (config) | Fixed | Reference line (peer portals only) |
| dataFragmentsDroppedWouldBlock | Counter | 0 | Any non-zero = data dropped due to queue full |
| unicastMsgsDroppedWouldBlock | Counter | 0 | Any non-zero = unicast messages dropped |

The two drop metrics are cumulative counters (see Dashboard 3 notes).
Use `increase(dataFragmentsDroppedWouldBlock[scrape_interval]) > 0` to
detect new drops.

Key derived metrics:

| Derived Metric | Formula | Alert |
|----------------|---------|-------|
| Endpoint queue utilization | dataBytesEnqueued / dataBytesEnqueuedLimit | Alert at 80% (before drops occur) |
| Peer queue utilization | unicastMsgBytesEnqueued / unicastMsgBytesEnqueuedLimit | Alert at 80% (peer portals only) |

## Dashboard 5 — Proxy Source and Receiver Inventory

Track the DRO's proxy source and receiver counts over time.
Sudden changes are an investigation trigger — they indicate that
something in the DRO network changed, but the cause requires
correlation with other dashboards (especially Dashboard 1) to diagnose.

| Metric | Type | Normal State | Alert Condition |
|--------|------|--------------|-----------------|
| proxyReceivers | Gauge | Stable baseline | Sudden change — investigate |
| proxySources | Gauge | Stable baseline | Sudden change — investigate |
| receiverTopics | Gauge | Stable | — |
| receiverPcrePatterns | Gauge | Stable | — |

**What sudden changes might mean:**

Proxy receivers are driven by receiver interest propagation across the
DRO network.
Proxy sources are driven by source advertisements.
A sudden change in either count is usually a topology or connectivity
event, not a problem with the topics themselves:

* **Jump up:** A new DRO came online (or reconnected) with a TRD that
has many receivers or sources — proxy receivers/sources are created on
other portals to forward data toward them.
Check if `gatewayCount` or `graphVersion` changed at the same time
(Dashboard 1).
* **Drop down:** A DRO went offline or a peer link dropped — proxy
receivers/sources for the unreachable TRDs are torn down.
Check `lastActivity` and peer state.
* **Gradual drift:** Applications joining or leaving TRDs over time.
Normal for dynamic environments, but sustained unexpected growth
warrants a look at topic resolution traffic.

**Limits of inference:**
These counts tell you *that* the DRO's forwarding state changed,
not *why*.
Always correlate with Dashboard 1 (topology) and Dashboard 3
(transport health) before concluding.

Establish baselines for your deployment, then alert on deviations
(e.g., any count changing by more than 10% in a 5-minute window).

## Gauge vs Counter Reference

When building queries, the distinction between counters and gauges
determines which functions to use.
Applying `rate()` to a gauge produces nonsensical values.

**Gauges** (graph directly; use `avg_over_time()`, `max_over_time()`):

| Metric | Why it is a gauge |
|--------|-------------------|
| arena, uordblks, fordblks, hblkhd, ordblks, hblks | Snapshots of current memory state |
| dataBytesEnqueued, unicastMsgBytesEnqueued | Current queue depth (goes up and down) |
| dataBytesEnqueuedMax, unicastMsgBytesEnqueuedMax | High-water marks (reset on stat interval) |
| dataBytesEnqueuedLimit, unicastMsgBytesEnqueuedLimit | Config values (constant) |
| proxyReceivers, proxySources, receiverTopics, receiverPcrePatterns | Current counts (go up and down) |
| gatewayCount, trdCount | Current topology counts |
| topologySignature | Opaque identifier (hash) — use for cross-DRO comparison and change detection only |
| lastActivitySec, lastActivityUsec | Timestamp-derived |
| recalcDurationUsec, proxyRecRecalcDurationUsec | Duration of last recalc. Also use `changes()` to derive frequency — see Dashboard 1. |

**Counters** (use `rate()` or `increase()`):

| Metric | Why it is a counter |
|--------|---------------------|
| lost | Cumulative packets lost |
| naksSent, nakPcktsSent | Cumulative NAKs sent |
| unrecoveredTmo, unrecoveredTxw | Cumulative unrecovered datagrams |
| ncfsRxDelay, ncfsShed, ncfsIgnored, ncfsUnknown | Cumulative NCF counts |
| duplicateData | Cumulative duplicate datagrams |
| dataFragmentsDroppedWouldBlock | Cumulative endpoint drops |
| unicastMsgsDroppedWouldBlock | Cumulative peer drops |
| graphVersion | Monotonically increasing topology version |

If your monitoring stack uses Prometheus naming conventions,
reserve the `_total` suffix for counters.
Several DRO daemon stats are gauges and should not carry that suffix.

## Additional Recommended Metrics

The daemon stats above cover the DRO-specific monitoring well.
The following additions strengthen coverage.

### Priority 1 — High Impact

| Metric | Why | Source |
|--------|-----|--------|
| Per-portal labels on all metrics | A single congested portal is invisible in aggregate numbers. Add a portal label to your exporter. | Exporter change |
| Peer RTT (min/mean/max) | Peer link quality; rising RTT precedes loss. Applies only if using peer portals. | `dro_mon.proto` Peer.Send: rtt_min, rtt_mean, rtt_max |
| Per-portal drop breakdown by reason | Different drop reasons (blocking, not_operational, queue_failure) need different responses. | `dro_mon.proto` Peer.Send: dropped_would_block, dropped_not_operational, dropped_queue_failure |

### Priority 2 — Recommended

| Metric | Why | Source |
|--------|-----|--------|
| tr_dgrams_dropped_ver, tr_dgrams_dropped_type, tr_dgrams_dropped_malformed | Topic resolution health — corrupt or version-mismatched TR datagrams. Should always be 0. | UM library context stats |
| tr_rcv_unresolved_topics | On a DRO, this counts proxy receivers with downstream interest but no source in the adjacent TRD — the gap between demand and supply. Non-zero can be normal (wildcard interest spanning topics not published in every TRD). Baseline it; alert on sudden increases, which indicate source failures or topic resolution breakdown. | UM library context stats |
| fragments_unrecoverably_lost (conditional) | On a DRO, largely redundant with Dashboard 3 transport-level stats for UDP transports. Known to under-count. Only add if your DRO has TCP transport sessions where per-transport NAK/unrecovered stats do not apply. OTR and late-join operate end-to-end between applications and do not affect this stat on the DRO. | UM library context stats |
| Peer batching stats (batches, min/avg/max per batch) | Forwarding efficiency indicator. Peer portals only. | `dro_mon.proto` Peer.Send |
| OS: CPU per-core utilization | The DRO runs 3 threads per portal (receive context, send context, and a third). The receive and send context threads do the forwarding work. If any core running one of these threads hits 100%, that portal is CPU-bound. Monitor per-core, not just total CPU. | OS monitoring |
| OS: Network interface drops/errors | Loss below the UM layer. | OS monitoring |
| OS: tnwgd process RSS/VSS | Complements glibc malloc stats with OS-level memory view. | OS monitoring |

## References

* [DRO Monitoring](https://ultramessaging.github.io/currdoc/doc/Gateway/html1/index.html#dromonitoring) — setup and configuration.
* [DRO Web Monitor](https://ultramessaging.github.io/currdoc/doc/Gateway/html1/index.html#umrouterwebmonitor) — field-level documentation for the web monitor.
* [UM Monitoring](https://ultramessaging.github.io/currdoc/doc/Operations/monitoring.html) — general UM monitoring best practices.
* [lbmmon.c](https://ultramessaging.github.io/currdoc/doc/example/lbmmon.c) — example monitoring collector.
* [[Monitoring Notes]] — UM library statistics guidance (context, receiver, source stats).
