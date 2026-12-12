---
id: P1-082
title: "Close remaining beginner-level source gaps: peak and bandwidth estimation, users to RPS, TTL jitter, headroom formula, TLS flow"
milestone: M1
type: research
owner: agent
review: agent
status: todo
priority: medium
depends_on: []
estimate: 1
outputs: []
---

## Context

Open beginner-level gaps recorded in P1-078 and P1-079 (proposed actions there were accept or follow-up):

- `back-of-envelope-estimation`: no source for a peak-to-average multiplier, bandwidth (QPS times response size) or comparison with one machine's capacity.
- `app-plus-database`: no source converting users to peak RPS, and no single-server benchmark numbers.
- `cache-stampede-hot-keys`: no source for TTL jitter on cache expiry; no beginner hot-key explanation.
- `capacity-headroom`: no source with a formula from load-test data to a headroom percentage.
- `dns-networking-basics`: no beginner source showing the TLS message flow with its latency cost (1 vs 2 round trips).
- `transactions-acid`: nothing on the Consistency letter of ACID.

## Tasks

1. For each item, look for one free source (official docs, operator post, textbook chapter); open it and read the relevant sections.
2. Register new sources as `candidate` with `verified_on`; record anything not found as a gap with a proposed action (accept, merge, drop).
3. Do not edit `curriculum/concepts.yaml`.

## Done criteria

- [ ] Every item above is closed or recorded as a gap with a proposed action
- [ ] `python scripts/validate.py` passes

## Notes

(Filled in during the work.)
