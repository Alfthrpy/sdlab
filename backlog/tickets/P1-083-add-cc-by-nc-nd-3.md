---
id: P1-083
title: "Add CC-BY-NC-ND-3.0 to the registry license list"
milestone: M1
type: infra
owner: agent
review: agent
status: todo
priority: medium
depends_on: []
estimate: 1
outputs: []
---

## Context

Found in P1-079 review. `scripts/validate.py` (`LICENSES`), `docs/conventions/content-schema.md` and `templates/source-entry.yaml` have `CC-BY-NC-ND-4.0` but not `CC-BY-NC-ND-3.0`. The Vattani cache-stampede paper (PVLDB 2015) states CC BY-NC-ND 3.0, so `vattani-cache-stampede-vldb15` is recorded `all-rights-reserved` (safe, since ND and NC both forbid adaptation).

## Tasks

1. Add `CC-BY-NC-ND-3.0` to the three places, with the same usage rule as the 4.0 value.
2. Add or adjust a fixture test in `tests/` and run `python -m unittest discover tests`.
3. Optionally switch `vattani-cache-stampede-vldb15` to the new value.

## Done criteria

- [ ] The value is accepted by the validator and documented
- [ ] `python -m unittest discover tests` and `python scripts/validate.py` pass

## Notes

(Filled in during the work.)
