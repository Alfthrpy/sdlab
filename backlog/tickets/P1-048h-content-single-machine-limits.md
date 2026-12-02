---
id: P1-048h
title: "Content: single-machine-limits"
milestone: M4
type: content
owner: agent
review: agent
status: review
priority: high
depends_on: [P1-083]
estimate: 1
outputs:
  - content/concepts/single-machine-limits/
---

## Context

Content production for the Unit 0 concept `single-machine-limits` (Batas satu mesin dan cara mengenalinya). Part of epic P1-048. Prerequisites: basic-monitoring, connection-pooling. Formats per concepts.yaml: ['lesson', 'quiz', 'lab'].

## Tasks

1. Run the `content-writer` subagent for `single-machine-limits`: lesson, questions, misconceptions (and lab.yaml only if `formats` lists a lab).
2. Run the `cold-reader` subagent on the lesson core; rewrite until its verdict is `clear` (writing-style.md, "Cold-read gate"). Write for the two layers: core for newcomers, `## Lebih dalam` for practitioners.
3. Run `content-reviewer` (a different subagent); fix its findings; second pass if the first has major findings.
4. Set the concept status to `review` in `curriculum/concepts.yaml`.
5. Record time and obstacles in Notes.

## Done criteria

- [x] All files in `content/concepts/single-machine-limits/` complete and pass the validator
- [x] `content-reviewer` passes
- [x] Concept status is `review` in concepts.yaml
- [x] `python scripts/validate.py` passes

## Notes

- Agents: content-writer (1 run), cold-reader (2 runs), content-reviewer (2 passes), all Sonnet.
- Cold-read: `clear` on both runs. Run 1 flagged the USE definition (unlabelled third question) and the number-heavy ceiling paragraph; both reworked (Stack Overflow and 2015 figures moved to `## Lebih dalam`). Run 2 found only a mild snag on the 80% five-minute-average example.
- Reviews: pass 1 pass with minor fixes (no majors; 97% x3 reasoning on a saturated reading, vCPU vs core wording versus connection-pooling, q06 not taught, q03/q05/q08/q10 leaks, missing markers). Pass 2 pass with minor fixes (no majors); its minors (q10 pool data, 73% as lower bound, USE-strategy marker, lock-contention claim, u7in per-vCPU explanation, q06 wording, q03 difficulty 2) were applied and not re-reviewed.
- Source access: brendangregg.com and stackoverflow.blog returned proxy 403 for the reviewer; all claims were checked against `references/notes/*.md` only (notes record raw pages read on 2026-11-17). Raw-page and text-similarity checks are still open.
- Prices and specs are dated November 2026 (price list published 2026-11-14), monthly figures are hourly price x 730 h.
- The decision rule for objective 3 (3x load on 4x vCPU is about 73% or more) and applying USE to the connection pool are the author's own reasoning, left unmarked.
- `lab.yaml` is illustrative (tune mode, one editable parameter `db.cores`); its pass/fail results come from hand arithmetic because the simulator catalog is not vendored. It models only CPU, so objective 1 is not practised in the lab.
