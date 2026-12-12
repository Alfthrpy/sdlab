---
source: saga-garcia-molina-1987-tr
read_by: agent
date: 2026-12-12
sections_read: ["Abstract", "1 Introduction", "2 User Facilities", "3 Saving Code Reliably", "4 Backward Recovery", "5 Forward Recovery", "6 Other Errors", "7 Implementing Sagas on Top of an Existing DBMS", "8 Parallel Sagas", "9 Designing Sagas (first page only)"]
---

# Notes: Sagas (Garcia-Molina and Salem, Princeton tech report CS-TR-070-87, January 1987)

> Notes are in English and in your own words. The PDF is a scanned typewritten report (no text layer), so it was read page by page as images: PDF pages 1 to 16 (report pages 1 to 14). The last four PDF pages (rest of section 9, conclusions, references) were not read. This is the Princeton technical report version; the conference version (SIGMOD 1987) was not opened because the ACM page was blocked in this session.

## Key points

- (1) Motivation is the long-lived transaction (LLT): one that runs for hours or days, so holding locks until commit blocks short transactions, raises the deadlock and abort rate (the cited analysis says deadlock frequency grows steeply with transaction size), and is more likely to be hit by a crash.
- (1) Idea: for some applications atomicity of the whole LLT can be relaxed without losing database consistency. The airline example splits a multi-seat booking into one sub-transaction per seat, releasing each seat lock right away, while still requiring that the whole booking either completes or is cancelled.
- (1) Definition: a saga is an LLT that can be broken into sub-transactions that may interleave with other transactions. Each sub-transaction is a real transaction, but the group is not atomic; any partial run must be compensated.
- (1) Each sub-transaction T(i) gets a compensating transaction C(i) that semantically undoes it. It need not restore the exact previous state, because other transactions may have changed the data in between (cancelling a seat by decrementing a count rather than restoring an old count). The guarantee is that either T1..Tn runs, or T1..Tj followed by Cj..C1 for some j before n.
- (1) Sagas differ from nested transactions in two ways: only two levels of nesting, and no atomicity at the outer level, so other transactions can see a saga's partial results.
- (2) Programmer-facing commands: begin-saga, end-saga, abort-saga, begin/end/abort-transaction, and an optional save-point that checkpoints application state.
- (3) Unlike an ordinary transaction, saga recovery needs application code: after a crash the system has to run either the missing steps or the compensations, so that code must be stored reliably (for instance as database objects entered by the first sub-transaction).
- (4) Backward recovery: a saga execution component logs every saga command and runs compensations in reverse order; after a crash, a saga without an end-saga record is treated as aborted and compensated from its last uncompensated step.
- (5) Forward recovery restarts from a save-point instead of undoing; with save-points at every step and no abort-saga, compensation is unnecessary, but it requires that every step eventually succeeds when retried.
- (6) If a compensating transaction itself fails because of a bug, the system is stuck; proposed answers are alternate code (recovery blocks) or manual repair, which is tolerable because a saga holds no locks while waiting.
- (7) A saga layer can be built above a DBMS that lacks the feature, using tables of active sagas and a background "saga daemon" that finds unfinished sagas after a crash.
- (8) Parallel sagas generalize the model with fork and join; compensation order inside each branch is reverse order, and a failure must stop every branch.
- (9, first page) Guidance on breaking an LLT into steps along natural business or data boundaries; compensation is hard in general (nothing undoes a missile launch) but often as easy as writing the forward step, such as cancelling a reservation.

## Citable numbers & facts

| Fact | Location | Context note |
| --- | --- | --- |
| Execution guarantee: T1..Tn, or T1..Tj, Cj..C1 with 0 <= j < n | 1 (report p. 3) | Compensation runs in reverse order |
| Deadlock frequency in the cited analysis grows with about the fourth power of transaction size | 1 (report p. 1) | Reported from another paper, 1981; do not cite as current |

## Relevant to concepts

- `distributed-transactions`: the original definition of saga and compensation, and the reasons for dropping isolation.
- `transactions-acid`: contrast between atomic long transactions and the relaxed saga model.
- `idempotency`: forward recovery depends on steps that can be safely rerun.

## Warnings

- 1987 setting centred on one DBMS (the intro's example mentions several airline databases): the saga manager lives inside or beside one DBMS; there are no microservices, message brokers or network partitions. Modern use in microservices is an adaptation (see azure-saga-pattern and microservices-io-saga).
- Scanned report: the title page misspells the first author's surname; the Princeton catalogue page gives the correct names. No license is stated; the page footer is a Princeton copyright line.
- Not peer-reviewed in this form (technical report); a conference version exists but its DOI was not verified here, so none is recorded.
