---
source: sre-login-capacity-management-2020
read_by: agent
date: 2026-12-12
sections_read: ["Whole article, pp. 49-56: Principles, Complexities, Resource Provisioning, Estimating Utilization, Redundancy, Capacity Planning, Best Practices, Evaluating a Service for Capacity, Conclusion"]
---

# Notes: SRE Best Practices for Capacity Management (Quesada Torres and Colish, ;login: Winter 2020)

> Notes are in English and in your own words. Read from the PDF text layer. The article is written for large multi-region services at Google; only parts apply to a single server.

## Key points

- (Principles) Capacity management has two halves: provisioning, which answers how much to run now, and planning, which forecasts what is needed later. Three aims pull against each other: use resources efficiently, stay reliable, and anticipate growth, because adding capacity can take a long time. The authors define utilization as the share of a resource in use.
- (Impact of resource shortages) When a resource on the critical path runs short, users first see higher latency; in the worst case requests queue up, wait until they time out and the service fails until load drops or it is restarted. Running out of storage makes writes fail; low memory or sockets can make a process crash, restart or thrash.
- (Estimating utilization, peak usage) Provisioning must be sized to the peak of the load pattern, not to the average, and the peak depends on the user base and time zones; utilization at peak should not hit 100 percent of what is allocated.
- (Estimating utilization, maximum peak utilization) Even at peak you do not want 100 percent: some runtimes start to misbehave (for example garbage collection thrashing) before CPU hits 100 percent, and a service dies on out-of-memory at 100 percent memory. Measuring peaks precisely at short time scales is hard for low-latency services. The article defines a "target utilization" per resource class as the highest level at which the service still works reliably, but it gives no numeric default.
- (Redundancy) Spare capacity is expressed as N+x. Worked examples: expected load 100 requests/s with 3 replicas and N+2 means one replica must carry all 100 rps, so each is provisioned for 100 and the total capacity is 300 rps, giving a maximum steady utilization of 33 percent; with 5 replicas and N+2 each carries about 34 rps, total capacity is 170, and maximum steady utilization is 59 percent. More, smaller replicas make redundancy cheaper (the five-replica setup costs about 57 percent of the three-replica one).
- (Latency-insensitive work and unknowns) Batch jobs, maintenance and experiments add to the peak unless deprioritized or moved off-peak; extra spare capacity should be added for unknown factors such as a slower library or a new requirement like encrypting all RPCs, but each addition costs money.
- (Capacity Planning) Planning forecasts demand at several future dates using history, growth, planned features and seasonal spikes; for each component, region and resource class a separate number is needed, so the count of numbers multiplies quickly.
- (Best Practices, Load Testing) Test with a scaled-down copy of the service driven at and beyond the intended utilization, while also triggering failovers, cache loss and rollouts; observe overload and recovery, and verify by measurement that the allocation really handles the stated load. Warning on extrapolation: if one instance with one CPU serves 100 requests/s, two such instances serving 200 is a fair assumption, but one instance with two CPUs serving 200 is not, because the bottleneck may not be the processor.
- (Best Practices, other) Prepare to decrease the impact of running out: degrade gracefully, shed load, use timeouts, quotas. Monitor requests per second, allocations, actual use, latency and errors, and alert when redundancy or forecasts fall short.
- (Evaluating a Service for Capacity) Five steps: estimate resources for the expected load from a hardware/resource template, apply the target utilization (using load tests to measure peak usage, maximum peak utilization, redundancy, latency-insensitive work and spare), consider time and region, forecast, and keep learning.

## Citable numbers & facts

| Fact | Location | Context note |
| --- | --- | --- |
| 100 rps expected, 3 replicas, N+2: provision 100 rps per replica, 300 total, 33% steady utilization | Cost of Redundancy, Figure 2 | Redundancy arithmetic |
| 5 replicas, N+2: about 34 rps each, 170 total, 59% steady utilization | Figure 2 | Same load, smaller replicas |
| 5-replica N+2 costs 56.6% of the 3-replica setup | The Cost of Redundancy | Authors' calculation |
| One 1-CPU instance serves 100 rps does not imply a 2-CPU instance serves 200 | Best Practices, Load Testing | Extrapolation warning |

## Relevant to concepts

- `capacity-headroom`: the vocabulary (peak usage, maximum peak utilization, target utilization, redundancy N+x), the reasons never to plan for 100 percent, and the redundancy arithmetic as a worked headroom calculation. Fits "decide with numbers whether the current server is still enough" when the learner supplies a measured per-server capacity.

## Warnings

- No formula that converts load-test results into a headroom percentage and no recommended utilization figure; the lesson must derive the calculation (measured capacity at the latency target, divided into forecast peak) and mark any target such as 70 percent as an example (see grafana-k6-map-capacity-envelope for one vendor's rule of thumb).
- Multi-region and forecasting parts are beyond a single-server unit.
- No license stated; USENIX copyright footer only.
