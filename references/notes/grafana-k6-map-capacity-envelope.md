---
source: grafana-k6-map-capacity-envelope
read_by: agent
date: 2026-12-12
sections_read: ["Whole page (Map your capacity envelope and apply the results)", "earlier steps of the learning path: not opened"]
---

# Notes: Map your capacity envelope and apply the results (Grafana k6 learning path)

> Notes are in English and in your own words. Read as raw HTML converted to text. A two-minute step in a vendor tutorial; the example numbers come from the vendor's demo app.

## Key points

- (Intro) Two kinds of load tests give two different boundaries. A stress test locates the degradation point, the first sign of strain (rising latency, a few failures), from which the system can often recover once load falls. A breakpoint test ramps continuously until the test's thresholds stop the run; that outer bound is where things are severely bad relative to the thresholds, and the page says it is not a recommended operating level.
- (Steps) Collect from the stress run either the load (virtual users and requests per second) where degradation began or the fact that it ran clean, and from the breakpoint run the load at which it stopped.
- (Zones table) Sketch zones from your own numbers: normal (service levels met, example 95th percentile under 350 ms and no errors), degradation (example 95th percentile of 1-2 s and 3-5 percent errors at about 40 virtual users), outer bound (example 95th percentile over 8 s and 20 percent or more errors at about 72 requests/s). With no degradation observed, use two zones: normal and outer bound.
- (Operational uses) Three decisions are shown. For autoscaling, start adding capacity at about three quarters of the degradation load (30 of 40 users in the example); if only a breakpoint reading exists, use roughly 70 percent of it (about 50 of 72 requests/s) and leave extra room because there was no observed buffer. For alerting, raise an emergency alarm somewhere under the breakpoint (60 rps in the example). For latency objectives, plan expected traffic so it stays inside the healthy zone with room before the next boundary.
- (Tip) After large infrastructure or dependency changes the measurements should be repeated, since an outdated envelope breeds false confidence.

## Citable numbers & facts

| Fact | Location | Context note |
| --- | --- | --- |
| Scale-out trigger at about 75% of the degradation load, or about 70% of the breakpoint load when nothing degraded | Pick one operational use | Page's examples (QuickPizza demo), not a standard |
| Outer bound is not a recommended operating level | Intro paragraph | Key distinction between ceiling and safe load |

## Relevant to concepts

- `capacity-headroom`: shows the step from a measured ceiling to a decision rule (operating point as a fraction of the measured limit, with margin), tied to a latency threshold rather than CPU alone. Fits the "compute headroom from load-test data" objective.

## Warnings

- Thin and vendor-specific (k6, Grafana Cloud links); no theory of why latency climbs near saturation, which the course should take from queueing material (see brooker-telling-stories-littles-law) and from the SRE capacity article.
- The percentages are examples. Do not present 70-75 percent as a universal rule; say it is a starting margin to be justified by the learner's own latency curve.
- No license stated; all rights reserved.
