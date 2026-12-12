---
source: cloudflare-blog-rate-limiting-2017
read_by: agent
date: 2026-12-12
sections_read: ["intro", "Let's just do this locally!", "All roads lead to Rome? Not with anycast!", "Storing counters", "Algorithms", "Sliding windows to the rescue", "Conclusion"]
---

# Notes: How we built rate limiting capable of scaling to millions of domains (Cloudflare, 2017)

> Notes are in English and in your own words. Whole post read from the raw page text (about nine minutes of reading).

## Key points

- (Intro) Cloudflare rate limiting counts requests that match a customer-defined rule, per client IP, and once a threshold is exceeded the edge answers with an error page so the origin never sees the traffic. Typical uses are login brute force, costly API calls and layer-7 floods.
- (Locally) The stock NGINX module does this per server and is cheap, but fails once requests spread across many servers, so shared state is needed; the post then frames the problem as doing that shared counting fast.
- (Anycast and counters) Anycast keeps one IP address landing in the same data center under normal conditions, so counters can live per data center (a memcached cluster sharded with consistent hashing) rather than globally; this avoids cross-region latency and availability problems.
- (Algorithms) The post compares four ways to count: (1) a fixed-window counter reset every period, simple but, as the post puts it, it lets regular traffic spikes through (the reviewer's reading: around the reset of the window); (2) keeping a timestamp for every request, accurate but heavy in memory and CPU for long windows; (3) leaky bucket, a counter that rises per request and drains at the allowed rate, with bucket size as the burst tolerance, accurate and cheap but two parameters to tune and not doable atomically with only GET/SET/INCR; (4) the sliding window approximation chosen by Cloudflare.
- (Sliding windows) The approximation weights the previous period's count by how much of that period still overlaps the sliding window, then adds the current count. Worked example in the post: limit 50 per minute, 42 requests last minute, 18 in the 15 seconds elapsed of this one, giving about 49.5. It assumes requests were evenly spread in the previous period, so it is approximate, but needs only two numbers per counter, one increment and one read.
- (Sliding windows) Accuracy check reported on 400 million requests from 270,000 sources: 0.003 percent wrongly decided, average rate error about 6 percent, a few sources slightly above the limit let through, none wrongly blocked.
- (Sliding windows) Performance trick: increments run asynchronously, and the hot path only checks a "mitigate this client" flag; once mitigation starts its end time is known, so servers can cache the decision in memory and stop querying the store.

## Citable numbers & facts

| Fact | Location | Context note |
| --- | --- | --- |
| 50 req/min limit, 42 previous plus 18 current (15 s in) gives 49.5 | Sliding windows to the rescue | Handy worked example for a lab |
| 0.003% wrong decisions, ~6% mean rate error on 400M requests, 270k sources | Sliding windows to the rescue | Cloudflare's own measurement |
| Attacks of up to 400,000 requests per second on one domain mitigated | Conclusion | 2017 figure |

## Relevant to concepts

- `rate-limiting`: the best free source found for comparing fixed window, sliding log, leaky bucket and sliding window counter, with trade-offs.
- `consistent-hashing`: sharding counters in a cache cluster (brief mention).
- `load-balancer-reverse-proxy`: why anycast changes where shared state must live.

## Warnings

- Written in 2017 for Cloudflare's edge, which relies on a memcached protocol limitation (no atomic multi-step operations); the choice of sliding window is partly driven by that constraint, so it is not a universal ranking.
- Calls NGINX's module a leaky bucket and does not discuss token bucket at all (see stripe-blog-rate-limiters and aws-apigw-throttling).
- Footer is a copyright line only; the CC BY-SA 2.0 notice on the page covers one photo, not the text.
