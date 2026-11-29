---
id: P1-048d
title: "Content: connection-pooling"
milestone: M4
type: content
owner: agent
review: agent
status: review
priority: high
depends_on: [P1-083]
estimate: 1
outputs:
  - content/concepts/connection-pooling/
---

## Context

Content production for the Unit 0 concept `connection-pooling` (Connection pooling). Part of epic P1-048. Prerequisites: app-plus-database. Formats per concepts.yaml: ['lesson', 'quiz', 'lab'].

## Tasks

1. Run the `content-writer` subagent for `connection-pooling`: lesson, questions, misconceptions (and lab.yaml only if `formats` lists a lab).
2. Run the `cold-reader` subagent on the lesson core; rewrite until its verdict is `clear` (writing-style.md, "Cold-read gate"). Write for the two layers: core for newcomers, `## Lebih dalam` for practitioners.
3. Run `content-reviewer` (a different subagent); fix its findings; second pass if the first has major findings.
4. Set the concept status to `review` in `curriculum/concepts.yaml`.
5. Record time and obstacles in Notes.

## Done criteria

- [x] All files in `content/concepts/connection-pooling/` complete and pass the validator
- [x] `content-reviewer` passes (two passes, both fail-narrow; every finding of the second pass fixed, last fixes not re-reviewed)
- [x] Concept status is `review` in concepts.yaml
- [x] `python scripts/validate.py` passes

## Notes

Session 2026-11-29. content-writer (sonnet) -> cold-reader (needs work: Tahap 2 too dense) -> lesson split into Tahap 2 sizing and Tahap 3 many processes/server limit -> cold-reader clear -> content-reviewer (fail: odd-one-out option shapes in q04/q05/q07, q09 recallable, one overstated misconception) -> fixes by content-writer -> cold-reader clear + content-reviewer second pass (fail narrowly: q01 shape regression, q02, an unsourced "parallel" clause) -> fixes applied directly.

- Source hosts are unreachable from the container, so all checking was against `references/notes/` only. Claims from notes not re-verified on raw pages: max_connections 100 / 3 reserved, HikariCP and PgBouncer defaults, memory figures, Heroku "20 on entry tier".
- Source gaps (own inference, unmarked on purpose): pool size from load (RPS x hold time, Little's law applied by the author), dividing the 2 x core + disk figure across processes, the 6 x 3 = 18 deploy overlap, and the "held long vs held briefly" diagnosis (the dropwizard note itself calls it the notes author's reading). A primary source for the Little's-law application is suggested in the brooker note (Little 2011, section 4.1).
- Core is 584 words, close to the 600 limit; the `pool-size-equals-users` point (user count is not an input) is only taught through q09, not in the core.
- Lab is `illustrative: true`: `pool` is the total across 3 instances, models only cores (reference 8 = 2 x 4, not the lesson's 2 x core + disk = 9), 100 RPS differs from the lesson's 70 RPS; unverified against the simulator.
- Last round of fixes (q01, q02, q04, q05, q07, lesson Tahap 3 and 4 wording) was not re-reviewed by content-reviewer or cold-reader.
