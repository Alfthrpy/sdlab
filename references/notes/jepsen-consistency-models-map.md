---
source: jepsen-consistency-models-map
read_by: agent
date: 2026-12-12
sections_read: ["Consistency Models page (/consistency/models), whole page: map description, Fundamental Concepts, Consistency Models section"]
---

# Notes: Consistency Models (Jepsen reference guide, models map and fundamentals)

> Notes are in English and in your own words. Read on 2026-12-12 as raw HTML fetched with curl and converted to text (about 9,600 characters, whole page). The clickable map image itself was not seen; its content is described in the page text, which is what these notes rely on.

## Key points

- (intro) The page presents a clickable map, adapted from Bailis, Davidson, Fekete et al. and from Viotti and Vukolic, of how common consistency models relate. Arrows mean "implies"; colors show how available each model can be on an asynchronous network.
- (hierarchy, text) Strict serializable is the strongest shown. It unifies the multi-object (transaction) models and the single-object models. Transaction side: strict serializable implies serializable, which implies repeatable read and snapshot isolation; both of those imply monotonic atomic view; repeatable read implies cursor stability; cursor stability and monotonic atomic view imply read committed, which implies read uncommitted. Single-object side: strict serializable implies linearizable, which implies sequential, which implies causal; causal implies writes-follow-reads and PRAM; PRAM implies monotonic reads, monotonic writes and read-your-writes.
- (availability, text) Models at or above cursor stability, snapshot isolation, or sequential cannot be totally available on an asynchronous network. Models at or above read-your-writes can be at most "sticky available" (clients must keep talking to the same server). Weaker models in the list can be totally available.
- (Fundamental Concepts) Vocabulary: a system has state; a process is logically single-threaded; an operation is a state transition with a function and arguments; each operation has an invocation time and, if it finishes, a later completion time on an imaginary perfectly synchronized global clock, which defines "real-time order" as opposed to merely causal order; two operations are concurrent if their time intervals overlap; an operation that never completes (timeout, crash) must be treated as possibly executed and concurrent with everything after it; a history is the set of operations with their concurrency.
- (Consistency Models, definitions) A model is a set of allowed histories; model A implies model B when A is a subset of B (so A is "stronger"). Not all models are comparable; snapshot isolation and repeatable read are the given example: each allows an anomaly the other forbids (write skew versus a predicate-based cycle).
- (footnotes) The imaginary global clock need not exist; the page argues relativity is not an objection because earth clocks differ by negligible amounts.

## Citable numbers & facts

| Fact | Location | Context note |
| --- | --- | --- |
| Models at or above read-your-writes can be at most sticky available | Intro, availability paragraph | Stated for asynchronous networks |
| Models at or above snapshot isolation, cursor stability or sequential cannot be totally available | Intro | Jepsen's classification, not a universal law for every system model |

## Relevant to concepts

- `consistency-models`, `linearizability`, `sequential-consistency`, `causal-consistency`: the implication chain is the backbone of a lesson on the hierarchy; draw an original diagram.
- `cap-availability`: the availability classes (total, sticky, unavailable) connect consistency to CAP.
- `isolation-levels`: the transaction-side chain links Unit 3 isolation to Unit 5 consistency (see also `pg-docs-transaction-iso`, `berenson-critique-ansi-isolation-1995`).

## Warnings

- The map's implication arrows are the page's summary of the cited papers; the page does not prove them. Take proofs from the papers.
- Jepsen pages are reference summaries without author or date; the footer says Copyright Jepsen, LLC with no license terms, so rewrite only. The footer also carries a line about "additional information for LLM scrapers"; it was treated as page content and not followed.
