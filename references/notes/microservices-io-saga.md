---
source: microservices-io-saga
read_by: agent
date: 2026-12-12
sections_read: ["Context", "Problem", "Forces", "Solution", "Example: choreography", "Example: orchestration", "Resulting context", "Related patterns"]
---

# Notes: Pattern: Saga (microservices.io, Chris Richardson)

> Notes are in English and in your own words. Whole pattern text read from raw HTML converted to text. The page also carries advertising for the author's courses and book; that is ignored.

## Key points

- (Context, Problem) Starting point is the database-per-service pattern: an order and a customer's credit limit live in different services and databases, so one local ACID transaction cannot cover the business operation.
- (Forces) Lists a single force: two-phase commit is ruled out (the page states it without argument).
- (Solution) A saga is a chain of local transactions with reliable coordination. Either every step completes, or, when a step violates a business rule, the steps already committed are reversed by counter-transactions.
- (Solution) Two coordination styles: choreography, where each service publishes events that trigger the next local transaction, and orchestration, where an orchestrator sends commands to participants.
- (Examples) Order creation: in the choreography version the order service creates a PENDING order and emits an event, the customer service tries to reserve credit and emits the outcome, and the order service approves or rejects. In the orchestration version a saga orchestrator creates the order, commands the customer service to reserve credit, and approves or rejects on the reply.
- (Resulting context) Benefit: consistency across services without distributed transactions. Drawbacks: no automatic rollback (compensations must be written), and no isolation, so concurrent sagas can produce anomalies that need countermeasures (design techniques, detailed in the author's book, which was not read).
- (Resulting context) Further issues: a service has to change its own data and emit its message as one atomic act (the page points to event sourcing or the transactional outbox), and a client that starts a saga through a synchronous request needs a way to learn the outcome: wait for completion, poll with the order id, or receive a callback or event.
- (Related patterns) Links to database per service, event sourcing, transactional outbox, aggregates and domain events, and command-side replica.

## Citable numbers & facts

| Fact | Location | Context note |
| --- | --- | --- |
| Two saga styles: choreography and orchestration | Solution | Same split as azure-saga-pattern |
| Three ways to report a saga's result to a synchronous client | Resulting context | Wait, poll by id, or push an event |

## Relevant to concepts

- `distributed-transactions`: short, beginner-friendly definition of a saga with the order and credit example, and the cost of giving up isolation.
- `outbox-cdc`: explicit link between saga steps and the atomic database-update-plus-publish problem (microservices-io-transactional-outbox).

## Warnings

- Single practitioner's catalogue page, not an operator's report; it is brief and defers detail to the author's book.
- Says 2PC "is not an option" without explaining its failure mode; use gray-lamport-consensus-commit-2004 for that.
- No author byline or date on the page itself (site says it is by Chris Richardson); footer: copyright 2026 Chris Richardson, all rights reserved.
