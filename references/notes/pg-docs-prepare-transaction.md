---
source: pg-docs-prepare-transaction
read_by: agent
date: 2026-12-12
sections_read: ["PREPARE TRANSACTION (whole reference page)"]
---

# Notes: PREPARE TRANSACTION (PostgreSQL documentation)

> Notes are in English and in your own words. Whole page read from raw HTML converted to text. The page was served as PostgreSQL 19 (the current release on 2026-12-12); the PostgreSQL 18 version of the page was also opened and the text read the same in the sections compared.

## Key points

- (Description) The command stops the current transaction from being tied to the session and stores its full state on disk, so that a later commit very probably succeeds even after a crash. Afterwards COMMIT PREPARED or ROLLBACK PREPARED, which any session may run (not only the one that prepared it), decides the outcome.
- (Description) From the issuing session it behaves like a rollback: no transaction is active and its changes are no longer visible; they reappear only if it is committed. If PREPARE itself fails, the transaction is rolled back.
- (Notes) The feature exists for an external transaction manager that coordinates atomic work across several databases or resources; the page advises against using it directly unless you are writing such a manager.
- (Notes) Restrictions: the transaction may not have touched temporary tables, created held cursors, or used LISTEN, UNLISTEN or NOTIFY. SET changes without LOCAL persist whatever happens later.
- (Caution) A prepared transaction keeps its locks and holds back VACUUM; left for long it can eventually force a shutdown to avoid transaction ID wraparound. The intended pattern is to resolve it as soon as the transaction manager has confirmed that the other participants are also prepared.
- (Caution) If nothing tracks prepared transactions, set max_prepared_transactions to zero so nothing can be left orphaned by accident.
- (Compatibility) It is a PostgreSQL extension used by transaction managers, some of which follow X/Open XA; the SQL side is not standardized. pg_prepared_xacts lists current prepared transactions.

## Citable numbers & facts

| Fact | Location | Context note |
| --- | --- | --- |
| Transaction identifier must be a string literal under 200 bytes | Parameters | |
| max_prepared_transactions = 0 disables the feature | Caution | Setting name only; default values were not read on this page |

## Relevant to concepts

- `distributed-transactions`: shows the database-side "prepare" half of two-phase commit, and the operational cost of transactions left in the prepared state (the course's label for them: in-doubt transactions; the page does not use that term) (held locks, vacuum blocked, wraparound risk).
- `transactions-acid`: durability of a prepared state across crash.

## Warnings

- Describes only a participant's side. The coordinator, the commit decision and the blocking problem when the coordinator fails are not on this page (see gray-lamport-consensus-commit-2004).
- Reference page, no discussion of when two-phase commit is a good idea.
