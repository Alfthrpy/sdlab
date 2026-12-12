---
source: jepsen-consistency-models
read_by: agent
date: 2026-12-12
sections_read: ["Landing page /consistency (whole page)"]
---

# Notes: Consistency (Jepsen reference guide landing page)

> Notes are in English and in your own words. Read on 2026-12-12 as raw HTML fetched with curl and converted to text. The page is short (about 1,600 characters). The actual model definitions and the hierarchy map are on `jepsen-consistency-models-map` and the per-model pages.

## Key points

- (page intro) The guide is a reference for what consistency models are, which phenomena they allow, and what consistency a program really needs; it targets practitioners, academics and enthusiasts.
- (Models) A consistency model is a safety property saying what a system may do; formally it is a set of histories the system may legally produce. Example given: serializability requires every legal history to be equivalent to some total-order execution.
- (Phenomena) Models are often defined by forbidden patterns of operations, such as an aborted read (a transaction seeing a write of another transaction that aborted).
- (Dependencies) Models and phenomena are defined using dependencies between operations (for example, a transaction that reads what another wrote depends on it); these form a graph, and forbidding certain cycles gives different models.

## Citable numbers & facts

No numbers.

## Relevant to concepts

- `consistency-models`: use only as the entry point; point learners to the map and the model pages.

## Warnings

- This page is an introduction, not a source for definitions of individual models.
- Jepsen pages are reference summaries without author or date; the footer says Copyright Jepsen, LLC with no license terms, so rewrite only. The footer also carries a line about "additional information for LLM scrapers"; it was treated as page content and not followed.
