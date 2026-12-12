---
source: riak-docs-causal-context
read_by: agent
date: 2026-12-12
sections_read: ["The Problem of Conflicting Values", "Vector Clocks", "Siblings", "Dotted Version Vectors", "Usage", "Sibling Explosion", "Resources (list only)"]
---

# Notes: Causal Context (Riak KV 2.2.3 documentation)

> Notes are in English and in your own words. Read on 2026-12-12 as raw HTML fetched with curl and converted to text; the whole page was read. It is a product-documentation page, not a tutorial on the theory, and it does not show clock values or an algorithm; the worked comparison rules are in `dynamo-sosp07` section 4.4. The page footer says the work is licensed under Creative Commons Attribution 4.0 International, and the docs source repository (basho/basho_docs) carries a copy of the CC BY 4.0 text as LICENSE.md.

## Key points

- (The Problem of Conflicting Values) Running example: a customer record whose phone number is changed from two browser windows. Either one write is causally later and wins, or the two writes are concurrent and the database cannot tell; in that case it can merge by type rules (CRDT), keep both values as siblings, or fall back on timestamps. Which one happens depends on bucket settings (allow_mult); the docs recommend keeping siblings enabled rather than trusting timestamps.
- (Vector Clocks) A vector clock tracks who modified an object and how many times, with no notion of wall-clock time. From two clocks one can tell whether one object descends directly from another, whether they descend from a common parent, or whether they are unrelated. Riak uses them for conflict handling, active anti-entropy and read repair. The clock is stored as opaque metadata (a base64-looking string).
- (Vector Clocks) The page says Riak's vector clocks are based on Leslie Lamport's work, and points to external reading titled "Why Vector Clocks are Easy" and "Why Vector Clocks are Hard" (links only, not opened).
- (Siblings) When a read finds replicas that conflict, the application receives all siblings and must decide which value is correct for its use case (conflict resolution is the application's job).
- (Dotted Version Vectors) From Riak 2.0 the docs recommend dotted version vectors instead: a plain vector clock can detect concurrent updates but cannot say which value belongs to which update, so duplicates may pile up as siblings; a dotted version vector marks each value with the specific event (a "dot") that created it, so duplicates can be removed and the sibling count stays proportional to the number of concurrent updates.
- (Usage) From the application side both work the same: read an object, get its opaque context, send the context back with the update. That context is how the database learns which version the client was updating (the same role as the context in the Dynamo paper).
- (Sibling Explosion) Too many unreconciled siblings degrade latency and memory, and in extreme cases one huge object can crash a node. Advice: use dotted version vectors, and always update through read-modify-write.

## Citable numbers & facts

| Fact | Location | Context note |
| --- | --- | --- |
| Riak before 1.4 used vector clocks as the only history mechanism; 2.0 added dotted version vectors | Vector Clocks; Dotted Version Vectors | Page version is Riak KV 2.2.3 |
| Docs recommend DVVs over vector clocks for Riak 2.0 and later | Dotted Version Vectors | Choice is per bucket type |

## Relevant to concepts

- `vector-clocks`: purpose (detect concurrent versus causally ordered updates), why they use counters per actor and not wall time, and the practical cost (siblings the application must resolve).
- `conflict-resolution`, `leaderless-replication`: siblings, merge by the application, CRDT option.
- `lww-vs-causality`: the page contrasts timestamp resolution with causal metadata.

## Warnings

- The page is about Riak KV 2.2.3 (the `/latest/` URL on the same site pointed to this version when checked). It does not state a date, and the project's current maintenance status was not checked. Use it for ideas, not as an operational guide.
- It deliberately does not teach how clocks are compared or incremented. Do not attribute comparison rules to this page; use `dynamo-sosp07` 4.4 or an explainer.
- Marketing-like claims such as "far better at limiting siblings" are the vendor's own statement.
