---
id: P1-063
title: "Human spot-check of content samples"
milestone: M5
type: review
owner: human
review: none
status: todo
priority: medium
depends_on: [P1-060, P1-061]
estimate: 1
outputs:
  - docs/spot-check.md
---

## Context

Human quality control over agent-reviewed content. The agent prepares the sample list (2 concepts per unit + 2 incidents).

## Tasks

1. Read the samples; note technical errors, confusing parts, and 'AI-made' impressions.
2. Write the findings (raw bullets are fine) — the agent creates fix tickets.

## Done criteria

- [ ] Findings recorded and fix tickets created

## Notes

Sample list (agent-prepared):

- Unit 0 (P1-048, drawn at random on 2026-12-02): `connection-pooling`, `basic-monitoring` (content in `content/concepts/<id>/`).
- Other units: to be added by their epics.
