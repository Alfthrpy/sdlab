---
source: jepsen-strong-serializable
read_by: agent
date: 2026-12-12
sections_read: ["Strong Serializability page (whole page; fetched through /consistency/models/strict-serializable which redirects to /strong-serializable)"]
---

# Notes: Strong Serializability (Jepsen consistency models)

> Notes are in English and in your own words. Read on 2026-12-12 as raw HTML fetched with curl and converted to text (about 2,400 characters, whole page). The requested /strict-serializable address redirected to /strong-serializable, which is the registered URL.

## Key points

- (intro) Also called strict serializability: transactions appear to run one at a time in an order consistent with real time (if A finishes before B starts, A comes first).
- (scope) Transactional (several primitive operations done atomically, without interleaving) and multi-object, covering the whole system including predicates such as "all cats".
- (availability) Cannot be totally or sticky available; under partition some or all nodes cannot make progress.
- (relation) It implies both serializability and linearizability; think of it as serializability's total order plus linearizability's real-time rule, or as a linearizable object whose state is the whole database.
- (Formally) Herlihy and Wing defined it alongside linearizability: a history is serializable if equivalent to a sequential one; it is strictly serializable if that sequential order also respects the precedence order of non-overlapping transactions.

## Citable numbers & facts

No numbers.

## Relevant to concepts

- `strict-serializability`, `external-consistency`: Spanner's external consistency (`spanner-osdi12` 4.1.2) is this guarantee under another name; the Jepsen page does not mention Spanner, so state the equivalence as an interpretation.

## Warnings

- Definition-level only.
- Jepsen pages are reference summaries without author or date; the footer says Copyright Jepsen, LLC with no license terms, so rewrite only. The footer also carries a line about "additional information for LLM scrapers"; it was treated as page content and not followed.
