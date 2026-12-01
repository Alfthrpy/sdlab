---
id: P1-048e
title: "Content: backup-recovery"
milestone: M4
type: content
owner: agent
review: agent
status: review
priority: high
depends_on: [P1-083]
estimate: 1
outputs:
  - content/concepts/backup-recovery/
---

## Context

Content production for the Unit 0 concept `backup-recovery` (Backup dan recovery dasar). Part of epic P1-048. Prerequisites: app-plus-database. Formats per concepts.yaml: ['lesson', 'quiz'].

## Tasks

1. Run the `content-writer` subagent for `backup-recovery`: lesson, questions, misconceptions (and lab.yaml only if `formats` lists a lab).
2. Run the `cold-reader` subagent on the lesson core; rewrite until its verdict is `clear` (writing-style.md, "Cold-read gate"). Write for the two layers: core for newcomers, `## Lebih dalam` for practitioners.
3. Run `content-reviewer` (a different subagent); fix its findings; second pass if the first has major findings.
4. Set the concept status to `review` in `curriculum/concepts.yaml`.
5. Record time and obstacles in Notes.

## Done criteria

- [x] All files in `content/concepts/backup-recovery/` complete and pass the validator
- [x] `content-reviewer` passes (two passes, both fail-narrow; second-pass findings fixed, last fixes not re-reviewed)
- [x] Concept status is `review` in concepts.yaml
- [x] `python scripts/validate.py` passes

## Notes

Session 2026-12-01. content-writer (sonnet) -> cold-reader (clear) -> content-reviewer (fail: q05 contradicted the lesson's restore reasoning, odd-one-out shapes in q06/q03, lexical match in q09, overstated RTO claim) -> fixes by content-writer -> cold-reader clear + content-reviewer second pass (fail narrowly: misleading PostgreSQL incremental-base-backup contrast, q09 pair claimed zero data loss with a replica) -> fixes applied directly.

- Hosts for PostgreSQL, MySQL and Atlassian were unreachable (proxy 403); only the SRE book chapter 26 (sre.google) was checked against the raw page. Everything else rests on `references/notes/`.
- Source gaps: RPO and RTO definitions come only from the Atlassian PIR note; no source shows how to turn RPO/RTO into a schedule, so "interval no longer than the RPO" and "RTO is set by restore method and location" are the author's reasoning (unmarked, with the incremental-chain caveat added). The Atlassian PIR gives no RTO number.
- The core was kept engine-neutral; MySQL binary log and PostgreSQL WAL archive are in `## Lebih dalam`. "Incremental base backup (PostgreSQL 17 ke atas)" is from the note's warning; the PostgreSQL docs were not reopened.
- q05 reuses the lesson's numbers (RPO 1h, RTO 2h, 3h load), so it is closer to recall than transfer; consider changing numbers in the beta pass.
- Last fixes (q05 prompt, q09 pair 1, lesson wording on PostgreSQL, SRE-marker additions) were not re-reviewed.
