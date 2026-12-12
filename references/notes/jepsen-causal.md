---
source: jepsen-causal
read_by: agent
date: 2026-12-12
sections_read: ["Causal Consistency page (whole page)"]
---

# Notes: Causal Consistency (Jepsen consistency models)

> Notes are in English and in your own words. Read on 2026-12-12 as raw HTML fetched with curl and converted to text (about 3,500 characters, whole page).

## Key points

- (intro) Causally related operations appear in the same order everywhere, but causally independent operations may be seen in different orders by different processes.
- (example) A chat object: one person asks "lunch?", two others answer "yes" and "no". One reader may see yes before no and another no before yes, but nobody sees an answer before the question. In a convergent causal system everyone eventually settles on one order of the independent replies.
- (availability) Sticky available: during a partition every client connected to a healthy node can continue, as long as it keeps talking to the same server. The page says a slightly stronger variant, real-time causal, is the strongest model achievable in an always-available, one-way-convergent system, and that most systems called causal actually provide such stronger properties.
- (choosing) If a total order is needed and you accept less availability, use sequential consistency. If total availability is required, causal and read-your-writes must be given up, but writes-follow-reads, monotonic reads and monotonic writes remain possible.
- (Formally) Rooted in Lamport's happens-before relation (potential causality through program order and message exchange). The page cites a 1993 paper of Ahamad, Neiger, Burns and others and recommends the freely readable paper by Mahajan, Alvisi and Dahlin as the more useful reference; Viotti and Vukolic split it into causal visibility, causal arbitration and datatype-consistent return values.

## Citable numbers & facts

No numbers.

## Relevant to concepts

- `causal-consistency`, `happens-before`, `vector-clocks`: the chat example is a ready-made scenario for an original diagram; vector clocks (`dynamo-sosp07` 4.4, `riak-docs-causal-context`) are one way to track the happens-before relation.

## Warnings

- The page does not explain how to implement causal consistency or how vector clocks relate to it.
- Jepsen pages are reference summaries without author or date; the footer says Copyright Jepsen, LLC with no license terms, so rewrite only. The footer also carries a line about "additional information for LLM scrapers"; it was treated as page content and not followed.
