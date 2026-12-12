---
source: vattani-cache-stampede-vldb15
read_by: agent
date: 2026-12-12
sections_read: ["Abstract", "1 Introduction", "2 Model", "3 Our results", "5 Implementation notes", "6 Experiments (first part)", "4 Analysis and the appendix: skimmed only, proofs not checked"]
---

# Notes: Optimal Probabilistic Cache Stampede Prevention (Vattani, Chierichetti, Lowenstein, PVLDB 2015)

> Notes are in English and in your own words. Read from the PDF text layer; figures are not in the text. The proofs were not verified.

## Key points

- (1) A cache stampede happens when a popular item expires and many requests all see the miss and all recompute the same value together. How many join the stampede depends on the request rate and also on how long one recomputation takes: 10 requests/s and a 3 second recompute means about 30 requests recompute the same thing.
- (1) The extra recomputation work can slow the shared database or service further, which makes recomputations take longer and pulls even more requests into the stampede, so the paper calls it a cascading failure.
- (1) Three known mitigations are compared. External recomputation: a separate background job refreshes items, which avoids stampedes but adds a daemon to run and wastes work on items nobody requests. Locking: only the request holding a per-key lock recomputes; the others need to wait, serve a stale copy or cope with no value, and the lock costs an extra write, a lock expiry to tune, and is not fault tolerant if the lock holder dies. Probabilistic early expiration: each request independently decides, with probability rising as expiry nears, to refresh early.
- (1, 2.2) A drawback of early expiration is choosing the decision distribution and the lack of guarantees about how big the stampede still is and how early refreshes happen; refreshing hourly statistics far before the hour mark would be bad.
- (2, 2.2) The model: each request "pretends to arrive a random gap later" and refreshes if the item would be expired by then. The gap's distribution is the design choice. Two quantities matter: stampede size (how many requests recompute) and early expiration gap (how much earlier than the real expiry the first refresh happens).
- (3) With a uniform gap distribution (used by a Perl caching library at the time) the trade-off is linear: to bring a stampede of n down to about the square root of n you must allow refreshes about as early as n/2 time units; example: a daily item, 1 minute recompute and 10,000 accesses per minute needs refreshes as early as 50 minutes before expiry to reach a stampede of 100.
- (3) With an exponential gap distribution ("XFetch") the stampede shrinks to a small constant while the early gap only grows with the logarithm of the request rate; the same example gives a stampede of about 2 to 3 requests with refreshes less than 10 minutes early. The paper also proves that no distribution that ignores the request rate can do asymptotically better, so the exponential one is optimal in that sense.
- (5) Implementation: store with the cached value the time it took to compute (delta) and the expiry. On each read, draw a random number in (0,1) and refresh if the current time plus (delta times a tunable factor beta times the negative natural log of that number) is at or past the expiry. Beta of 1 works without tuning to the request rate; larger beta refreshes earlier. The extension of the cache TTL by the early gap should be corrected so early refreshes do not accumulate.
- (6) On a one-week trace of a popular Goodreads cache item (hourly tag statistics, about 10 seconds to recompute) the exponential rule kept stampedes mostly at size 1 or 2 with none above 8, while the uniform rule gave an average near 10 and occasional stampedes of 20 or more. With a 1 minute recompute (a higher effective rate) the exponential rule kept every stampede at 10 or less while the uniform rule exceeded 80 at times. A synthetic burst test showed the exponential rule was robust to bursts.

## Citable numbers & facts

| Fact | Location | Context note |
| --- | --- | --- |
| 10 req/s x 3 s recompute = about 30 requests in the stampede | 1 | Simple illustration of stampede size = rate x recompute time |
| Uniform gap: need about n/2 early to cut stampede to sqrt(n) | 3, Theorem 6 | Linear trade-off |
| Exponential gap, lambda 1: early gap about log n, stampede about 2.4 for the daily example | 3, Theorem 7 | Example in the text |
| Goodreads trace: process rate about 140 (10 s recompute) and about 840 (1 min recompute) | 6 | Real traffic of one item, 2015 |

## Relevant to concepts

- `cache-stampede-hot-keys`: the clearest statement of why a stampede grows with recompute time, plus the three mitigation families (background refresh, locking, probabilistic early refresh) with their costs, and a rule that needs no tuning. Complements the Cloudflare post, which shows the same idea in code.

## Warnings

- Sections 4 and the appendix are proofs; not needed for the course.
- The paper does not cover hot keys on a single cache node, only the expiry problem.
- License is CC BY-NC-ND 3.0 (not in the validator's list); recorded as all-rights-reserved and rewrite-only.
