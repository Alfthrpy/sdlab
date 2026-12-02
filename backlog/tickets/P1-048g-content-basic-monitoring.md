---
id: P1-048g
title: "Content: basic-monitoring"
milestone: M4
type: content
owner: agent
review: agent
status: review
priority: high
depends_on: [P1-083]
estimate: 1
outputs:
  - content/concepts/basic-monitoring/
---

## Context

Content production for the Unit 0 concept `basic-monitoring` (Monitoring dasar - log, metrik, dan health check). Part of epic P1-048. Prerequisites: request-lifecycle. Formats per concepts.yaml: ['lesson', 'quiz'].

## Tasks

1. Run the `content-writer` subagent for `basic-monitoring`: lesson, questions, misconceptions (and lab.yaml only if `formats` lists a lab).
2. Run the `cold-reader` subagent on the lesson core; rewrite until its verdict is `clear` (writing-style.md, "Cold-read gate"). Write for the two layers: core for newcomers, `## Lebih dalam` for practitioners.
3. Run `content-reviewer` (a different subagent); fix its findings; second pass if the first has major findings.
4. Set the concept status to `review` in `curriculum/concepts.yaml`.
5. Record time and obstacles in Notes.

## Done criteria

- [x] All files in `content/concepts/basic-monitoring/` complete and pass the validator
- [x] `content-reviewer` passes
- [x] Concept status is `review` in concepts.yaml
- [x] `python scripts/validate.py` passes

## Notes

- Agents: content-writer (1 run), cold-reader (2 runs), content-reviewer (2 passes), all Sonnet.
- Cold-read: `clear` on both runs (first draft, then the text after review fixes); one minor snag each (the 1%/5 s average arithmetic, now spelled out).
- Reviews: pass 1 pass with minor fixes (2 major: golden-signals sentence mis-sourced and backwards, overstated load-balancer claim; plus Q01/Q06 option-length leaks, provenance narration, near-translation of the SRE 100 ms example). All fixed. Pass 2: no major findings; its minors (q05 explanation, q01 length, q07 distractor, OWASP/AWS marker placement, counter gloss, Prometheus phrasing) were applied and not re-reviewed.
- Source access: prometheus.io, grafana.com, owasp.org and postgresql.org were not reachable for the reviewer; those claims were checked against `references/notes/*.md` only. SRE ch.6 and the AWS Builders' Library page were reopened raw. The text-similarity check against source wording for the unreachable hosts is still open. The registry says PostgreSQL 18.6, the live page says 18.7; not checked.
- Error is defined as a percentage of requests (the lesson's own choice; the Grafana note lists a count). Q03 depends on it.
- The "do not tie the dependency check to automatic restart" advice is the author's reasoning for a single machine, not a source claim; Q07 tests it.
