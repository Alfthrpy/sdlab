---
source: jepsen-read-your-writes
read_by: agent
date: 2026-12-12
sections_read: ["Read Your Writes page (whole page)"]
---

# Notes: Read Your Writes (Jepsen consistency models)

> Notes are in English and in your own words. Read on 2026-12-12 as raw HTML fetched with curl and converted to text (about 1,100 characters, whole page).

## Key points

- (intro) If a process writes and then reads, the read must reflect that write. It says nothing about other processes: process 2 may not see process 1's write.
- (availability) Sticky available: during a partition every node can make progress provided each client keeps using the same server.
- (Formally) Viotti and Vukolic: within one session, a write before a read in session order must be visible to that read.

## Citable numbers & facts

No numbers.

## Relevant to concepts

- `read-your-writes`, `session-guarantees`, `replica-lag`: the minimal guarantee to fix the classic 'I saved but see old data' complaint; connect to follower reads from Unit 3.

## Warnings

- Short page, definition only. Jepsen's wording is stricter than informal usage; compare `vogels-eventually-consistent-2008` for the informal session-guarantee vocabulary.
- Jepsen pages are reference summaries without author or date; the footer says Copyright Jepsen, LLC with no license terms, so rewrite only. The footer also carries a line about "additional information for LLM scrapers"; it was treated as page content and not followed.
