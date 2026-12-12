---
source: azure-saga-pattern
read_by: agent
date: 2026-12-12
sections_read: ["intro", "Context and problem", "Solution (key concepts, choreography, orchestration)", "Problems and considerations", "Potential data anomalies in sagas", "Strategies to address data anomalies", "When to use this pattern"]
---

# Notes: Saga distributed transactions pattern (Azure Architecture Center)

> Notes are in English and in your own words. Whole page read from raw HTML converted to text. The page title in the browser tab is "Saga Design Pattern"; the on-page heading is "Saga distributed transactions pattern".

## Key points

- (Context and problem) In a single database, ACID is provided by the engine. With one database per service it is not, and the page names two-phase commit style transactions next to the saga pattern in a sentence that reads garbled in the source; reading it as 'two-phase commit is a poor fit here' is the reviewer's interpretation.
- (Solution) A saga splits a business transaction into local transactions, each committed inside one service; each step triggers the next through an event or message, and if a step fails, compensating transactions reverse the earlier committed steps.
- (Key concepts) The page sorts steps into three kinds: compensable (can be undone by a counter-action), the pivot (no way back once it succeeds, so everything after it has to finish), and retryable steps after the pivot, which must be idempotent so the saga can always reach its end.
- (Choreography) Services react to each other's events with no coordinator. Good for small workflows with few services; drawbacks are that the flow is hard to follow as steps are added, risk of cyclic dependencies between participants, and hard integration testing.
- (Orchestration) A central orchestrator tells participants what to do, tracks state, and runs compensation on failure. Better for complex flows and avoids cyclic dependencies; drawbacks are extra coordination logic, and the orchestrator itself becomes something that can fail and stall every saga.
- (Problems and considerations) Needs a different design mindset, is hard to debug as participants grow, cannot roll back data that participants already committed, needs idempotent handling of transient failures, needs monitoring of saga progress, and compensations can themselves fail and leave an inconsistent state.
- (Data anomalies) Because there is no isolation across services, sagas can suffer lost updates, dirty reads and non-repeatable reads.
- (Countermeasures) The page lists semantic locks, commutative updates, a pessimistic ordering of steps, re-reading values before updating, versioning operations, and choosing the concurrency mechanism by business risk (for example sagas for low-risk updates, distributed transactions for high-risk ones).
- (When to use) Fits when consistency is needed across services without tight coupling and rollback by compensation is acceptable; not suited to tightly coupled transactions, compensations needed in early participants, or cyclic dependencies.

## Citable numbers & facts

| Fact | Location | Context note |
| --- | --- | --- |
| Step taxonomy: compensable, pivot, retryable | Key concepts in the Saga pattern | Useful for a lesson diagram |
| Choreography vs orchestration trade-off table | Choreography / Orchestration | Pros and cons stated qualitatively |

## Relevant to concepts

- `distributed-transactions`: the most complete free statement found of saga mechanics, pivot step, anomalies and countermeasures, plus when not to use it.
- `idempotency`: retryable steps must be idempotent.
- `outbox-cdc`: reliably publishing the event that triggers the next step (the page itself only links to the Idempotent Consumer pattern).

## Warnings

- Vendor documentation; examples are generic but the surrounding catalogue promotes Azure services.
- Names two-phase commit only as an alternative; it does not explain 2PC (see pg-docs-prepare-transaction and gray-lamport-consensus-commit-2004).
- Page metadata shows a creation date (ms.date 2025-02-25) and a later update; footer is only a Microsoft copyright line, so no license is stated on the page.
