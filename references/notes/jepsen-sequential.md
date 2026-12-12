---
source: jepsen-sequential
read_by: agent
date: 2026-12-12
sections_read: ["Sequential Consistency page (whole page)"]
---

# Notes: Sequential Consistency (Jepsen consistency models)

> Notes are in English and in your own words. Read on 2026-12-12 as raw HTML fetched with curl and converted to text (about 1,900 characters, whole page).

## Key points

- (intro) Operations appear to happen in one total order that respects each process's own program order; no real-time constraint across processes.
- (availability) Cannot be totally or sticky available; under partition some or all nodes cannot make progress.
- (staleness) A process may lag far behind others and read stale state, but once it has seen an effect of another process it never goes back to a state before it. Combined with the single total order this makes the model strong for programmers.
- (choosing) Need real-time guarantees (e.g. telling another process by a side channel and expecting it to see the event)? Use linearizability. Need total availability and no total order? Use causal consistency.
- (Formally) Lamport defined it in 1979 for multiprocessor memory; Viotti and Vukolic break it into a single total order, PRAM (per-process order), and datatype-consistent return values.

## Citable numbers & facts

No numbers.

## Relevant to concepts

- `sequential-consistency`: definition and the contrast with linearizability (no real-time clause). ZooKeeper reads are described as sequentially consistent in `zookeeper-docs-internals`.

## Warnings

- Only definition-level content.
- Jepsen pages are reference summaries without author or date; the footer says Copyright Jepsen, LLC with no license terms, so rewrite only. The footer also carries a line about "additional information for LLM scrapers"; it was treated as page content and not followed.
