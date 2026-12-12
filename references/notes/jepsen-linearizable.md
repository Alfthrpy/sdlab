---
source: jepsen-linearizable
read_by: agent
date: 2026-12-12
sections_read: ["Linearizability page (whole page)"]
---

# Notes: Linearizability (Jepsen consistency models)

> Notes are in English and in your own words. Read on 2026-12-12 as raw HTML fetched with curl and converted to text (about 2,000 characters, whole page).

## Key points

- (intro) Linearizability is one of the strongest single-object models: every operation appears to take effect atomically at some point, in an order consistent with real time. If operation A finishes before B starts, B must appear after A.
- (availability) It cannot be totally available or sticky available; during a network partition some or all nodes cannot make progress.
- (scope) It is a single-object model but "object" varies: a key in a key-value store, a table, or a database, but never guaranteed across separate tables or databases.
- (when to use others) For linearizability across several objects the page points to strict serializability; if real-time constraints are not needed but all processes should see one order, to sequential consistency.
- (Formally) Introduced by Herlihy and Wing in 1990. A history is linearizable if an equivalent sequential history exists whose order respects the real-time order and the object's single-threaded semantics. Viotti and Vukolic restate it as three constraints: a single total order, real-time consistency, and return values that follow the datatype's rules.

## Citable numbers & facts

No numbers.

## Relevant to concepts

- `linearizability`: definition and the real-time clause; the `etcd-docs-api-guarantees` and `zookeeper-docs-internals` pages show real systems (linearizable writes, optional stale reads).
- `cap-availability`: cannot be available under partition.

## Warnings

- Only the definition and scope; there are no examples of anomalies on the page, so lessons need original examples.
- Jepsen pages are reference summaries without author or date; the footer says Copyright Jepsen, LLC with no license terms, so rewrite only. The footer also carries a line about "additional information for LLM scrapers"; it was treated as page content and not followed.
