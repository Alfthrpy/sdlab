---
id: P1-079
title: "Close thin-coverage source gaps: estimation, ACID, hot keys, sessions, headroom"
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

Found in the P1-023 review. These concepts are mapped, but their sources are thin, abstract-only, or do not cover every objective, and no existing gap ticket (P1-072 to P1-078) covers them:

- `back-of-envelope-estimation`: only `dean-software-engineering-advice-slides` (image-only PDF, license unknown) and a partial `brooker-telling-stories-littles-law`; nothing teaches QPS, storage, or bandwidth estimation (coverage.md B1).
- `transactions-acid`: `pg-docs-mvcc-intro` is a short intro and `pg-docs-transaction-iso` covers isolation only; nothing on atomicity or durability (WAL).
- `cache-stampede-hot-keys`: no read source for the hot-key objective; `nishtala-memcache-nsdi13` was read at abstract level only.
- `stateless-services-sessions`: no source compares signed-cookie, shared-store, and sticky sessions; `twelve-factor-app` has only the factor list read.
- `capacity-headroom`: no source on computing headroom from load-test data.
- `app-plus-database`: `craver-stack-overflow-architecture-2016` is not single-server and is flagged "read fully before approval"; no source for sizing users and RPS.
- Abstract-only sources with no ticket: `nishtala-memcache-nsdi13`, `tene-how-not-to-measure-latency`, `flp-impossibility-1985`.

## Tasks

1. For each concept above, find one or two free sources that cover the missing objective, or record a gap with a proposed action (accept, merge, drop).
2. Read the three abstract-only sources in full and update their registry notes.
3. Register new sources as `candidate` with `verified_on`. Do not edit `curriculum/concepts.yaml`; a follow-up updates the mapping once sources are approved.

## Done criteria

- [x] Every task above is done or recorded as a gap with a proposed action
- [x] `python scripts/validate.py` passes

## Notes

Fourteen new `candidate` entries and five re-read existing entries in `references/registry.yaml`, all opened on 2026-12-12 and reopened by `source-verifier` (verdict: pass, conditional on minor fixes; all applied). Reading notes: 19 files in `references/notes/`. No wrong numbers or invented metadata were found.

| Concept | Result | Entries |
| --- | --- | --- |
| `back-of-envelope-estimation` | **Partly closed.** The Pastebin walkthrough teaches storage per item and period, the seconds-per-month conversion and average QPS. Still missing: a peak multiplier, bandwidth (QPS times response size), comparison with one machine's capacity. Proposed action: **accept** for QPS and storage; the lesson derives the rest as labelled assumptions; follow-up in P1-082. | `sdp-pastebin-usage-estimate` (T5, CC-BY-4.0) |
| `transactions-acid` | **Mostly closed.** Atomicity, durability and the WAL are well covered by the PostgreSQL tutorial, WAL pages and SQLite's atomic-commit page (rollback-journal mode only). The Consistency letter has no source. Proposed action: **accept** (the lesson states the app-level meaning itself); listed in P1-082. | `pg-docs-tutorial-transactions`, `pg-docs-wal-intro`, `pg-docs-wal-reliability`, `pg-docs-wal-async-commit` (T2, PostgreSQL license), `sqlite-atomic-commit` (T2, public domain) |
| `cache-stampede-hot-keys` | **Mostly closed.** Stampede, locking, background and probabilistic early refresh are covered; hot keys by Nishtala 3.2.3 and 3.3 plus a thin ElastiCache checklist. No source for TTL jitter and no beginner hot-key explanation. Proposed action: **accept** with lesson-level reasoning for jitter; listed in P1-082. | `vattani-cache-stampede-vldb15` (T3), `cloudflare-blog-sometimes-i-cache-2024` (T2), `aws-elasticache-performance-efficiency-pillar` (T2); `nishtala-memcache-nsdi13` re-read in full |
| `stateless-services-sessions` | **Closed by combination.** No single source compares the three session styles; Django (cookie vs stored sessions and cookie risks), ALB (stickiness mechanics), twelve-factor (the rule) and OWASP (revocation, expiry) together cover it. The cost of a shared session store and the downsides of stickiness are the course's own reasoning, not sourced. Proposed action: **merge**. | `django-docs-sessions`, `aws-alb-sticky-sessions` (T2), `owasp-session-management-cheat-sheet` (T5, CC-BY-SA-4.0); `twelve-factor-app` re-read |
| `capacity-headroom` | **Partly closed.** Target and maximum utilization and N+x arithmetic (3 replicas with N+2 gives 33% steady load) plus one vendor's 70-75% rule of thumb; no source turns load-test data into a headroom percentage. Proposed action: **accept**; the lesson derives headroom as measured capacity at the latency target against forecast peak and labels any percentage as an example; P1-082. | `sre-login-capacity-management-2020` (T2), `grafana-k6-map-capacity-envelope` (T2 as first-party vendor tutorial; do not approve without a stronger companion) |
| `app-plus-database` | **Gap for users to RPS.** Craver was read in full: a 2016 multi-server fleet (about 2,400 requests per second on average that day, derived), with only one sentence that a single web server works but is not wise. Proposed action: **merge** the sizing part into the estimation chain and keep Craver only as evidence that big boxes go far; P1-082. | `craver-stack-overflow-architecture-2016` (re-read) |
| Abstract-only sources | **Done.** Nishtala read in full (leases cut database queries from 17K to 1.3K per second; one key can carry 20% of a server's requests). Tene's talk was read from its 73 slides only, the video was not watched. FLP read in full; DOI `10.1145/3149.214121` added and confirmed on Crossref. | `nishtala-memcache-nsdi13`, `tene-how-not-to-measure-latency`, `flp-impossibility-1985` |

- Verifier fixes applied: an unsupported savepoint claim removed from the PostgreSQL tutorial note; the Cloudflare post's "production" statement stated correctly; ElastiCache and OWASP notes stop attributing course inferences to the pages; Django note records the repository license check and why `all-rights-reserved` stays (BSD-3-Clause is not in the registry list and was not shown to cover the docs); ALB `url` and title moved to the canonical page and section; k6 entry retyped from `docs` to `article`; Tene slide numbers and a PostgreSQL entry title corrected.
- Decisions for a human: `twelve-factor-app` keeps `all-rights-reserved` although the repo LICENSE is MIT text covering documentation files (`rewrite-only` makes it moot for now); Tene's `published` is InfoQ's "Recorded at" date while the talk is QCon SF 2015.
- Follow-up tickets opened: **P1-081** (sweep `pg-docs-*` entries from PostgreSQL 18 to 19; the `/docs/current/` pages are now 19 and about 12 entries still say 18), **P1-082** (remaining beginner-level gaps from P1-078 and P1-079), **P1-083** (add `CC-BY-NC-ND-3.0` to the license list; the Vattani paper is recorded `all-rights-reserved` meanwhile).
- Not done: no entry is `approved`; `concepts.yaml` and `coverage.md` unchanged.
- `validate.py`: 0 errors, 31 warnings (existing kinds).
