---
source: cloudflare-blog-sometimes-i-cache-2024
read_by: agent
date: 2026-12-12
sections_read: ["Whole post: intro, Background, Setup, Expectation about cache revalidation, The usual solution: a cache lock, First dive into probabilities, Adaptive cache revalidation, Optimal cache stampede solution, Conclusion"]
---

# Notes: Sometimes I cache: implementing lock-free probabilistic caching (Cloudflare Blog, Thibault Meunier, 2024-12-26)

> Notes are in English and in your own words. Read as raw HTML converted to text; figures are not in the text. The code (JavaScript for Cloudflare Workers) was read but is not needed for the lesson.

## Key points

- (Intro) Plain HTTP caching: serve from cache, fetch from the origin on a miss, repeat when the entry is old. To protect the origin from too many simultaneous fetches you can add a cache lock, also called request collapsing.
- (Background) The stampede example: a popular cat picture is requested 10 times per second, the image server can take about 1 per second, and the entry expires after a day. At expiry all concurrent requests miss and hit the origin together, which overloads it. Once the cache is refilled the problem stops.
- (Expectation about revalidation) Revalidating a few minutes before the expiry (here 5 minutes) is not enough alone: without collapsing, every request in that window revalidates, so the stampede just moves earlier.
- (The usual solution) A lock service per key: a request that gets the lock goes to the origin, others keep serving the stale entry. The post says locks are simple, deterministic and scale well, but add a network hop and another thing that can be unavailable.
- (First dive into probabilities) Without any lock, each request can roll a die and go to the origin only with a small probability p; the chance that at least one request has gone out after t seconds at rate r is 1 minus (1 minus p) to the power r times t. With 10 requests/s, p of 1/10 sends about 1 request/s and p of 1/500 about one every 5 seconds.
- (Adaptive cache revalidation) A fixed p only works for a known request rate: at 1 request/s the refresh might never trigger before expiry, at 10,000/s it overshoots. A better scheme uses a probability that is tiny far from expiry and rises as expiry nears, so that a high-rate key refreshes early and a low-rate key still refreshes before it expires. The post shows a stepped table (1/100000 five minutes out up to 1 at expiry) and then a smooth exponential version.
- (Optimal solution) The smooth version is taken from the Vattani, Chierichetti and Lowenstein paper (see vattani-cache-stampede-vldb15): refresh probability rises exponentially as expiry approaches, with one steepness parameter, no per-rate tuning and no lock.
- (Conclusion) The author says in practice you may never need this: make the origin faster, or use a CDN cache or the standard stale-while-revalidate mechanism of HTTP caches; Cloudflare's own KV and CDN cache already use a lock.

## Citable numbers & facts

| Fact | Location | Context note |
| --- | --- | --- |
| Example: 10 req/s on a popular key, origin handles 1 req/s | Background | Toy numbers, good for a lab |
| Revalidation window 5 minutes before a 1 day TTL | Expectation about cache revalidation | Example setting |
| P(at least one early refresh) = 1 - (1 - p)^(r x t) | First dive into probabilities | Simple probability a learner can compute |

## Relevant to concepts

- `cache-stampede-hot-keys`: a readable explanation of stampede and two mitigations (lock/collapse, probabilistic early refresh) with the costs of each, and the practical advice to prefer stale-while-revalidate or a CDN where available. Does not mention TTL jitter (random spread of expiry times across many keys) explicitly.

## Warnings

- The worked example is a small image service on one vendor's platform; the post says the approach was used in a production worker implementation but gives no measurements or incident.
- It covers a single hot item expiring; it says nothing about a hot key overloading one cache node.
- No license stated (all rights reserved); do not copy code or figures.
