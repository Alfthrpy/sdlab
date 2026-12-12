---
id: P1-081
title: "Sweep pg-docs registry entries from PostgreSQL 18 to 19"
milestone: M1
type: research
owner: agent
review: agent
status: todo
priority: medium
depends_on: []
estimate: 1
outputs: []
---

## Context

Found in P1-079 review. `/docs/current/` of PostgreSQL now serves version 19 (released 2026-11-19), but about 12 `pg-docs-*` registry entries still record `PostgreSQL 18 (18.6)` (research protocol rule 5: use the newest version). The verifier diffed `pg-docs-mvcc-intro` (identical) and `pg-docs-transaction-iso` (section number change and one new paragraph on `ON CONFLICT DO SELECT` in Read Committed); the others are unchecked.

## Tasks

1. List every registry entry whose `version` says PostgreSQL 18.
2. Reopen each page on the 19 docs, compare with the notes, and update `version`, `accessed`, `verified_on` and any note that changed.
3. Do not edit `curriculum/concepts.yaml`.

## Done criteria

- [ ] Every `pg-docs-*` entry points to and records the current version, or records why not
- [ ] `python scripts/validate.py` passes

## Notes

(Filled in during the work.)
