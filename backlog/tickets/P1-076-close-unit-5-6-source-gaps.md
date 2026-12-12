---
id: P1-076
title: "Close Unit 5-6 source gaps: vector clocks, Zab, TrueTime, SLO alerting, tracing"
milestone: M1
type: research
owner: agent
review: agent
status: done
priority: medium
depends_on: []
estimate: 1
outputs: []
---

## Context

Gap items B9 and B12 in `references/coverage.md`. B11 (reading `tail-at-scale-cacm13` in full) is blocked for agents and stays with the owner. B12: drop adaptive concurrency from v1.

## Tasks

1. B9: find sources for vector clocks, Zab, and TrueTime detail; read the Jepsen model pages used by Unit 5.
2. B12: find beginner SLO-based alerting, SRE book tracing/release-engineering chapters; read `dapper-2010` in full.
3. Register new sources as `candidate` with `verified_on`; note anything not found as a gap.

## Done criteria

- [x] Every task above is done or recorded as a gap with a proposed action
- [x] `python scripts/validate.py` passes

## Notes

Eleven new `candidate` entries and five re-read existing entries in `references/registry.yaml`, all opened on 2026-12-12 as raw text and reopened by `source-verifier` (verdict: pass with required fixes; all applied). Reading notes are in `references/notes/`. Adaptive concurrency limits are dropped from v1 as the ticket says; B11 (Tail at Scale) stays with the owner.

| Gap | Result | Entry |
| --- | --- | --- |
| B9a vector clocks | **Closed.** Dynamo section 4.4 read in full (comparison rules, Figure 3 example, truncation) plus the Riak causal-context page for the practical angle (no clock values there). Dynamo 4.6-4.7 still unread. | `dynamo-sosp07` (T3, re-read), `riak-docs-causal-context` (T2, CC BY 4.0) |
| B9b Zab | **Partly closed.** The official ZooKeeper Internals page covers zxid and epoch, leader activation, the safety argument and the Paxos comparison, but never uses the name "Zab". The Zab paper itself is a gap. Proposed action: a follow-up to register and read the Yahoo! Labs report YL-2010-0007 "Dissecting Zab" (Junqueira, Reed, Serafini, 27 pages) at `https://cwiki.apache.org/confluence/download/attachments/24193444/yl-2010-007.pdf`. I opened its first pages (title, authors, report number match; no license text there); its content and license are not yet checked. | `zookeeper-docs-internals` (T2, Apache-2.0 from the repo, page footer elsewhere says all rights reserved, usage `rewrite-only`) |
| B9c TrueTime | **Closed.** Sections 3, 4.1-4.2, 5.1-5.3 of the Spanner paper read in full; 2, 5.4 and appendix A not read. This also closes most of C3 for `spanner-osdi12`. | `spanner-osdi12` (T3, re-read) |
| B9d Jepsen model pages | **Closed.** The models map, linearizable, sequential, causal, strong serializable, read-your-writes and monotonic reads read in full. All-rights-reserved, no license stated. Jepsen is a third-party consultancy guide, so Tier 2 is a weaker fit than vendor docs. | `jepsen-consistency-models`, `jepsen-linearizable` (re-read); six new `jepsen-*` entries |
| B9 optional split-brain incident | **Gap.** One search found no verifiable first-party coordination-service postmortem. Proposed action: reuse `github-mysql-ha-2018` (Tier 4 material, already has `split-brain`) for Unit 5 by adding 5 to its units, or search GitHub or Cloudflare postmortems later. | none |
| B12a SLO-based alerting | **Partly closed.** The workbook chapter was read in full, but it is not beginner level (assumes SLO and error-budget knowledge, Prometheus syntax). Proposed action: **accept**; teach with `sre-book-slo-ch4` and `sre-workbook-implementing-slos`, and use approaches 1, 4 and 6 of the chapter for beginners. | `sre-workbook-alerting-on-slos-ch5` (T1, CC BY-NC-ND 4.0) |
| B12b tracing and release engineering | **Closed.** The SRE book has no tracing chapter (checked its table of contents); chapter 12 is the one place tracing appears (a Dapper case study and the request-id advice, first part only skimmed); chapter 8 read in full. | `sre-book-release-engineering-ch8`, `sre-book-effective-troubleshooting-ch12` (T1) |
| B12c Dapper in full | **Closed.** 14-page PDF read in full; numbers match. | `dapper-2010` (T3, re-read) |

- Verifier fixes applied: `jepsen-consistency-models-map` notes had a 27-word run copied from the page (golden rule 3); the hierarchy and availability bullets are now restated in my own structure, with the "generalized definition" caveat for snapshot isolation added. Dapper note said "some dozens" of applications needed manual propagation; the paper gives 40 C++ and 33 Java, so it now says roughly 70.
- **Broken existing entries (needs a ticket):** `zookeeper-docs-overview` and `zookeeper-docs-recipes` now return 404 because `/doc/current/` moved from 3.9 to 3.10. Working pages: `https://zookeeper.apache.org/doc/r3.9.4/zookeeperOver.html` and `.../recipes.html` (pinned 3.9), or `https://zookeeper.apache.org/doc/current/developer/recipes/` on 3.10. The 3.10 pages carry no Apache license header, so repointing means re-deriving the license, as done for `zookeeper-docs-internals`. Fits P1-077 (pin moving URLs); `zookeeper-docs-internals` has the same moving-alias risk and needs a version pin there too. I did not edit these approved entries.
- Optional nits left: some `topics` tags are our own labels, not words on the page (`external-consistency`, `session-guarantees`, `leaderless-replication`); the concept ids in the notes' "Relevant to concepts" lists are suggestions, not checked against `concepts.yaml`.
- Not done: no entry is `approved`; `coverage.md` rows B9 and B12 and `concepts.yaml` are unchanged. Owner: confirm the accept proposals for B12a and the Zab and split-brain gaps.
- `validate.py`: 0 errors, 31 warnings (existing kinds).
