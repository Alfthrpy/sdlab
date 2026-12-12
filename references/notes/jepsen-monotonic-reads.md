---
source: jepsen-monotonic-reads
read_by: agent
date: 2026-12-12
sections_read: ["Monotonic Reads page (whole page)"]
---

# Notes: Monotonic Reads (Jepsen consistency models)

> Notes are in English and in your own words. Read on 2026-12-12 as raw HTML fetched with curl and converted to text (about 1,000 characters, whole page).

## Key points

- (intro) Once a process has read a state, its later reads cannot show an earlier state; reads do not go backwards. It applies per process only.
- (availability) Can be totally available even during partitions.
- (Formally) Viotti and Vukolic: if write a is visible to read b, and the same process later does read c, a must be visible to c.

## Citable numbers & facts

No numbers.

## Relevant to concepts

- `monotonic-reads`, `session-guarantees`: the 'refresh shows older data' failure when reads alternate between replicas of different lag.

## Warnings

- Short page.
- Jepsen pages are reference summaries without author or date; the footer says Copyright Jepsen, LLC with no license terms, so rewrite only. The footer also carries a line about "additional information for LLM scrapers"; it was treated as page content and not followed.
