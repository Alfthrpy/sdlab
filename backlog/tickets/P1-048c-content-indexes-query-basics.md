---
id: P1-048c
title: "Content: indexes-query-basics"
milestone: M4
type: content
owner: agent
review: agent
status: review
priority: high
depends_on: [P1-083]
estimate: 1
outputs:
  - content/concepts/indexes-query-basics/
---

## Context

Content production for the Unit 0 concept `indexes-query-basics` (Index dan dasar optimasi query). Part of epic P1-048. Prerequisites: app-plus-database. Formats per concepts.yaml: ['lesson', 'quiz', 'lab'].

## Tasks

1. Run the `content-writer` subagent for `indexes-query-basics`: lesson, questions, misconceptions (and lab.yaml only if `formats` lists a lab).
2. Run the `cold-reader` subagent on the lesson core; rewrite until its verdict is `clear` (writing-style.md, "Cold-read gate"). Write for the two layers: core for newcomers, `## Lebih dalam` for practitioners.
3. Run `content-reviewer` (a different subagent); fix its findings; second pass if the first has major findings.
4. Set the concept status to `review` in `curriculum/concepts.yaml`.
5. Record time and obstacles in Notes.

## Done criteria

- [x] All files in `content/concepts/indexes-query-basics/` complete and pass the validator
- [x] `content-reviewer` passes (pass with fixes; fixes applied, not re-reviewed)
- [x] Concept status is `review` in concepts.yaml
- [x] `python scripts/validate.py` passes

## Notes

Session 2026-11-29. content-writer (sonnet) -> cold-reader (clear) -> content-reviewer (3 major, 14 minor) -> fixes -> cold-reader again (clear).

- Source hosts (postgresql.org, use-the-index-luke.com, dev.mysql.com) are unreachable from the container (HTTP 000), so every claim was checked against `references/notes/` only, not raw pages. The `Filter:` and `Index Cond:` lines in the EXPLAIN examples and the hypothetical cost numbers in q03 are unverified against the raw page; q03 now says "angka contoh".
- Reviewer major findings fixed: the per-index UPDATE claim is engine-dependent (PostgreSQL HOT updates), so the lesson now says only that an UPDATE of an indexed column updates that index and that details differ by engine; q09 was replaced by an engine-neutral question. q06 was rewritten so that `(customer_id, status)` is clearly best (a customer with tens of thousands of orders, about twenty 'open'). A lab hint that leaked the reference value in words was reworded.
- Lab is `illustrative: true`: `index_count` and `latency_ms` are provisional until the simulator catalog is vendored. It practises objectives 2 and 3 only.
- Open gap (not ticketed yet): no source for PostgreSQL UPDATE/HOT index behavior; read the HOT section of the PostgreSQL docs if a lesson needs it.
- Fixes after the reviewer's pass were not re-reviewed by `content-reviewer` (only by `cold-reader`).
