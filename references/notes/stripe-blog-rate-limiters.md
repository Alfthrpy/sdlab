---
source: stripe-blog-rate-limiters
read_by: agent
date: 2026-12-12
sections_read: ["Introduction", "Rate limiters and load shedders", "Using different kinds of rate limiters in concert", "Building rate limiters in practice", "Conclusion"]
---

# Notes: Scaling your API with rate limiters (Stripe, 2017)

> Notes are in English and in your own words. Whole post read from the raw page text (about two screens of prose). The post links a GitHub gist with Stripe's implementation; the gist was not opened.

## Key points

- (Intro) Rate limiting is justified by four situations: one user causing a traffic spike, a buggy client script, a user flooding low-priority calls that crowd out critical ones, and internal trouble that forces dropping work. The author's first advice is that extra capacity alone stops being enough once an API is in production.
- (Rate limiters and load shedders) A rate limiter only fits when clients can slow down without changing the outcome of their work. A load shedder differs: it ignores who is calling and reacts to the health of the whole system, dropping low-priority traffic so the core keeps working.
- (Request rate limiter) The first and most important limiter: each user gets at most N requests per second. Stripe applies the same limit in test and live mode so scripts behave the same after moving to production, and later added a short burst allowance for real-time events such as flash sales.
- (Concurrent requests limiter) Caps how many requests one user may have in flight at once instead of requests per second. It targets expensive endpoints: slow responses make clients retry, and retries add load to an already stressed resource. Using it asks clients to adopt a "fork N workers" style rather than "hammer and back off on 429".
- (Fleet usage load shedder) Reserves a share of fleet capacity for critical request types (for example creating a charge) by counting in-flight requests per class in Redis; non-critical calls beyond their share are refused with 503.
- (Worker utilization load shedder) The last line of defence. When workers back up it sheds traffic class by class, from test-mode traffic up through GETs and POSTs, keeping critical methods. Shedding and restoring must both be gradual, otherwise the system flaps between overloaded and idle.
- (Building in practice) Token bucket is the algorithm used: one bucket per user in a central store (Redis), a token removed per request, tokens dripped back at a fixed rate, empty bucket means reject.
- (Building in practice) Rollout lessons: make the limiter fail open if its own code or Redis breaks; return an actionable error and choose 429 versus 503 deliberately; keep kill switches behind feature flags and alert on trigger counts; dark-launch each limiter first to see what it would block before enforcing.
- (Conclusion) Introduce limiters in order: request rate limiter first, the other three later as scale demands.

## Citable numbers & facts

| Fact | Location | Context note |
| --- | --- | --- |
| Four limiter types in production: request rate, concurrent requests, fleet usage shedder, worker utilization shedder | Using different kinds of rate limiters in concert | Stripe-specific design |
| Example reservation of 20% of the fleet for critical requests, leading to 503 for non-critical overflow | Fleet usage load shedder | Illustrative number from the post |
| Trigger counts that month: millions (request limiter), 12,000 (concurrent limiter), 100 (worker utilization shedder) | each limiter section | 2017 figures, only to show relative frequency |

## Relevant to concepts

- `rate-limiting`: per-user token bucket, the concurrent-requests variant, burst allowance, and the 429-versus-503 choice.
- `load-shedding`: priority classes and gradual shedding (related registry entries: sre-book-handling-overload-ch21, aws-builders-load-shedding).
- `retry-backoff-jitter`: the argument that retries from impatient clients worsen overload.

## Warnings

- Written in 2017; Stripe's limits and behaviour have changed since (check current Stripe docs before quoting numbers).
- Token bucket is named but not explained in depth: no leaky bucket or window algorithms here (see cloudflare-blog-rate-limiting-2017).
- Company blog by the operator, so it shows one design, not a survey. Footer is only a copyright line, no license.
