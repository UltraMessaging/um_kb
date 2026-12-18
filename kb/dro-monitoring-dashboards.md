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
&nbsp;&nbsp;&nbsp;&nbsp;&bull; [Dashboard 6 — Topic Resolution Wire Traffic](#dashboard-6--topic-resolution-wire-traffic)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&bull; [Why This Matters](#why-this-matters)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&bull; [DRO Topic-Resolution Timing](#dro-topic-resolution-timing)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&bull; [Setup](#setup)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&bull; [Metrics](#metrics)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&bull; [TMR Topic-Use (Local Endpoint &rarr; App)](#tmr-topic-use-local-endpoint-rarr-app)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&bull; [DRO Cross-Portal Interest](#dro-cross-portal-interest)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&bull; [General TR Packet Counts](#general-tr-packet-counts)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&bull; [Per-Entry Identity](#per-entry-identity)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&bull; [Alert Conditions](#alert-conditions)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&bull; [Correlation with Other Dashboards](#correlation-with-other-dashboards)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&bull; [Limitations](#limitations)  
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
This article organizes the DRO daemon statistics into six dashboards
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

## Dashboard 6 — Topic Resolution Wire Traffic

The dashboards above use the DRO's built-in protobuf stats.
This dashboard adds **wire-level topic resolution visibility**
using [TRsniffer](https://github.com/UltraMessaging/UMTools/tree/master/TRSNIFFER)
(V0.6+), an external sniffer that passively monitors LBMR multicast traffic
and exposes metrics via the Prometheus
[textfile collector](https://github.com/prometheus/node_exporter#textfile-collector).

This fills a gap that protobuf stats do not cover:
per-topic interest lifecycle, topic-use query volume, and
DRO cross-portal interest management events.

### Why This Matters

The DRO maintains topic interest across portals using two
wire-level mechanisms:

| Mechanism | Wire Type | Direction | Purpose |
|---|---|---|---|
| **TMR topic-use** | `LBMR_HDR_TYPE_TOPIC_MGMT` | Portal &rarr; local apps | "Are you still using this topic?" Sent when TQRs stop flowing. |
| **DRO Interest** | `LBMR_TNWG_TYPE_INTEREST` | Portal &rarr; portal | "Domain N has interest in topic X." Refreshed periodically; cancelled when interest ends. |

TMR topic-use queries are **suppressed** while application TQRs are
actively flowing — the DRO already knows receivers are alive.
They appear only after TQRs stop **and** the DRO's internal
suppression window elapses.
This makes TMRs a signal of **quiet or departed receivers**, not
steady-state traffic.
In single-DRO topologies TMRs may not appear at all — the DRO's
resolver can track local context state internally without wire probes.
TMRs are most relevant in **multi-DRO peer configurations** where
remote DROs cannot see local context state.

DRO Interest records (`TNWG_INTEREST`) flow continuously while
cross-domain interest exists.
They are the **primary observable signal** for topic interest health:
- **Refreshes climbing** = healthy, receiver domain is active.
- **Refreshes stop** (hit count freezes) = receiver departed or became
  unreachable.  The DRO does not always send an explicit cancel —
  interest may simply age out when refreshes stop.
- **Cancel flag** = explicit interest withdrawal (more common in
  multi-DRO peer topologies).

Correlate with Dashboard 5 (proxy receiver count) to confirm
departures.

### DRO Topic-Resolution Timing

The `<endpoint>` configuration controls the timing chain that
determines when TMRs and interest messages fire.
Defaults are shown; tune them for your monitoring cadence.

| Element | Setting | Default | Controls |
|---|---|---|---|
| `<topic-use-query>` | `periodic-interval` | 300000 (5 min) | How often the DRO checks if receivers are still interested |
| | `timeout` | 3000 (3 s) | Retry interval between TUQ probes within one cycle |
| | `max` | 5 | Maximum TUQ probes per cycle before giving up |
| `<remote-topic>` | `timeout` | 300000 (5 min) | How long forwarded interest survives without confirmation |
| | `check-interval` | 90000 (90 s) | How often stale forwarded interest is checked |
| `<remote-topic-interest>` | `min-interval` | 1000 (1 s) | Interest message rate (doubles to max-interval) |
| | `max-interval` | 60000 (1 min) | Ceiling for interest message interval |
| `<context-query>` | `periodic-interval` | (varies) | Context name discovery and liveness probing |
| | timeout | 900000 (15 min) | Context deleted if query goes unanswered |

**Suppression rule:**
Application TQRs suppress topic-use-query generation.
As long as a receiver is sending TQRs for a topic, the DRO will
not send TMR probes for that topic.
TMRs only fire in the gap after TQRs stop and before the
`remote-topic timeout` expires.

### Setup

Build TRsniffer V0.6 (requires Linux; no UM libraries needed):

```
gcc -g -pthread -lm -o TRsniffer TRsniffer.c lbmotid.c TS_util.c
```

Run on a host that can receive the DRO's TR multicast traffic.
Listen on each portal's TR multicast group:

```
./TRsniffer \
  -m 224.9.10.11:12965 \
  -m 224.9.10.12:12966 \
  -s 10 \
  -M /var/lib/node_exporter/textfile \
  -f -l 0x83
```

| Flag | Purpose |
|---|---|
| `-m <group:port>` | TR multicast group to listen on (one per portal endpoint). Repeat for each portal's `resolver_multicast_address:port`. |
| `-s <sec>` | Stats dump and Prometheus file update interval. Match your Prometheus scrape interval. |
| `-M <dir>` | Write `trsniffer.prom` to this directory. Point `node_exporter --collector.textfile.directory` here. |
| `-f` | Suppress per-packet log lines (stats-only mode). Recommended for production. |
| `-l 0x83` | Log mask: `PRINT_STATS \| PRINT_ERROR \| PRINT_WARNING \| PRINT_TMR`. |
| `-C <sec>` | Optional: clear accumulated per-topic lists every N seconds. Useful to detect topic churn. |

### Metrics

#### TMR Topic-Use (Local Endpoint &rarr; App)

| Metric | Type | What It Measures |
|---|---|---|
| `trsniffer_tmr_total` | Counter | Total TMR packets observed (all types) |
| `trsniffer_tmr_topic_use_total` | Counter | TOPIC_USE queries: DRO asking "are you still interested?" |
| `trsniffer_tmr_topic_use_response_total` | Counter | TOPIC_USE responses: app confirming "yes" |
| `trsniffer_tmr_leave_total` | Counter | LEAVE_TOPIC queries: receiver unsubscribing |
| `trsniffer_tmr_leave_response_total` | Counter | LEAVE_TOPIC responses |
| `trsniffer_tmr_use_topics` | Gauge | Unique topic entries in the TOPIC_USE list |
| `trsniffer_tmr_leave_topics` | Gauge | Unique topic entries in the LEAVE list |

#### DRO Cross-Portal Interest

| Metric | Type | What It Measures |
|---|---|---|
| `trsniffer_dro_interest_total` | Counter | Total DRO interest records (adds + refreshes + cancels) |
| `trsniffer_dro_interest_cancel_total` | Counter | Interest cancellations (receiver left, topic no longer needed cross-domain) |
| `trsniffer_dro_interest_refresh_total` | Counter | Interest refreshes (periodic keep-alive of existing interest) |
| `trsniffer_dro_interest_pattern_total` | Counter | Wildcard pattern interest records |
| `trsniffer_dro_interest_topics` | Gauge | Unique topic entries under active DRO interest |

#### General TR Packet Counts

| Metric | Type | What It Measures |
|---|---|---|
| `trsniffer_lbmr_packets_total` | Counter | Total LBMR packets on monitored groups |
| `trsniffer_tir_total` | Counter | Topic Information Records (source advertisements) |
| `trsniffer_tqr_total` | Counter | Topic Query Requests (receiver queries) |

### Per-Entry Identity

Each TMR and DRO Interest stats entry includes identity fields
for tracing back to the originating portal:

```
test/tmr/topic1: LBMR_TMR_TOPIC_USE ,from:10.1.2.3:48182,CtxID:0x2375c6975c5aef0b,domain:100
```

| Field | Meaning |
|---|---|
| `from:IP:port` | Source address of the LBMR packet |
| `CtxID:0x...` | 8-byte context ID of the sender (from LBMR options) |
| `domain:N` | Domain ID of the sending portal (matches `<domain-id>` in DRO config) |
| `DRO_V` / `App_V` | Whether the sender is a DRO portal or an application |

The domain ID maps to the portal name in the DRO configuration
(e.g., domain 100 = "London-Prod").

### Alert Conditions

**DRO Interest (primary — always observable):**

| Condition | PromQL Example | Meaning |
|---|---|---|
| Interest refresh rate dropping | `rate(trsniffer_dro_interest_total[5m])` dropping toward 0 | Receivers departing — the DRO stopped refreshing interest for one or more topics. This is the strongest departure signal. |
| Interest cancellations | `rate(trsniffer_dro_interest_cancel_total[5m]) > 0` | Explicit cross-domain interest withdrawal (multi-DRO peer topologies). Correlate with Dashboard 5 proxy receiver count. |
| Topic count drop | `delta(trsniffer_dro_interest_topics[10m]) < -5` | Multiple topics lost interest in a short window — possible app restart or connectivity event. |

**TMR (secondary — may be infrequent):**

| Condition | PromQL Example | Meaning |
|---|---|---|
| TMR queries appearing | `rate(trsniffer_tmr_topic_use_total[5m]) > 0` | DRO is probing stale interest. Signals TQRs stopped and the DRO is verifying receivers are still alive. |
| TMR queries without responses | `rate(trsniffer_tmr_topic_use_total[5m]) > rate(trsniffer_tmr_topic_use_response_total[5m])` | Receivers are not answering probes — likely exited without sending LEAVE. |
| LEAVE storm | `rate(trsniffer_tmr_leave_total[1m]) > 10` | Many receivers unsubscribing rapidly — app shutdown or mass disconnect. |

### Correlation with Other Dashboards

| Signal | Cross-reference |
|---|---|
| TMR queries appearing + proxy receiver count stable (Dashboard 5) | Receivers alive but stopped sending TQRs. Normal after `resolver_query_max_duration`. |
| DRO Interest cancels + proxy receiver drop (Dashboard 5) | Genuine receiver departure. Check topology (Dashboard 1) for peer link issues. |
| TMR queries + no responses + `unrecoveredTmo` rising (Dashboard 3) | Receiver may be unreachable due to transport-level loss. |
| DRO Interest topics rising + `dataBytesEnqueued` rising (Dashboard 4) | New interest driving more cross-domain forwarding than the queue can absorb. |

### Limitations

- TRsniffer is a **passive wire sniffer**, not part of the DRO.
  It must run on a host that can receive the portal's TR multicast traffic.
- It cannot see **unicast TR** (lbmrd-based resolution) or encrypted TR
  without additional configuration.
- TMRs are **infrequent by design** — the DRO suppresses them when TQRs
  are active, and in single-DRO topologies the resolver may track
  state internally without sending wire probes.
  Absence of TMRs does not indicate a problem.
  In multi-DRO peer deployments, TMRs are more likely to appear as
  peer DROs cannot observe each other's local context state.
- DRO Interest records may use **silent timeout** (refreshes stop)
  rather than explicit cancel flags, depending on the DRO topology.
  Monitor the refresh rate, not just the cancel counter.
- Per-topic Prometheus labels are not currently exported (the per-topic
  breakdown is in the stats dump and log output, not in the `.prom` file).
  For per-topic alerting, parse the TRsniffer log or stats dump.
- TRsniffer V0.6 also fixes a **pre-existing V0.5 bug** where TMR topic
  names were truncated by 12 characters due to struct-pointer arithmetic
  in the TMR decode path.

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
