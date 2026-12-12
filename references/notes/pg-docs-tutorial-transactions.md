---
source: pg-docs-tutorial-transactions
read_by: agent
date: 2026-12-12
sections_read: ["3.4 Transactions (whole page)"]
---

# Notes: PostgreSQL 19 Documentation, 3.4. Transactions (Tutorial)

> Notes are in English and in your own words. Whole page read from raw HTML converted to text. The page was served as PostgreSQL 19 (current on 2026-12-12).

## Key points

- (3.4, opening) A transaction bundles several steps into one all-or-nothing unit. Until it finishes, other concurrent transactions cannot see its in-between states, and if something stops it midway none of its steps leave a mark.
- (3.4, bank example) The running example is a payment that needs four UPDATE statements (two accounts, two branch totals). The point is that a failure between the statements must never leave money debited but not credited, so the four statements are grouped.
- (3.4, atomicity paragraph) The page defines "atomic" from the viewpoint of other transactions: the work either happened completely or did not happen. It also notes that atomicity covers visibility, not only the final stored result: partial work of an open transaction is hidden and everything becomes visible together at commit.
- (3.4, durability paragraph) The second guarantee is stated separately: once the database has told the client the transaction is complete, it must survive a crash right after. The mechanism named in one sentence is that all changes are logged to permanent storage (disk) before completion is reported.
- (3.4, syntax) A transaction block is BEGIN ... COMMIT. Without BEGIN, each statement runs in its own implicit transaction. Some client libraries open and commit transactions automatically on your behalf.
- (3.4, ROLLBACK) ROLLBACK instead of COMMIT cancels all changes made so far in the block.
- (3.4, error state) After an error inside a block the transaction is not over; it sits in an aborted state where only COMMIT or ROLLBACK are accepted, and both of them then just roll back.
- (3.4, savepoints) SAVEPOINT / ROLLBACK TO let you throw away a part of a transaction and keep the rest. (The page says that after an error the transaction only accepts COMMIT or ROLLBACK; that savepoints are a way to continue after an error is outside knowledge, not stated on this page.)

## Citable numbers & facts

| Fact | Location | Context note |
| --- | --- | --- |
| Each statement outside BEGIN/COMMIT is its own transaction | 3.4 | PostgreSQL behavior; autocommit modes differ per client library |
| An errored block accepts only COMMIT or ROLLBACK, both roll back | 3.4 | |

## Relevant to concepts

- `transactions-acid`: plain-language atomicity (including the visibility side) and durability, with a banking example that fits Indonesian learners' intuition (transfer between accounts). Isolation is only touched ("invisible until complete"); use pg-docs-transaction-iso for levels.

## Warnings

- The page never says "ACID" or names consistency; the lesson has to supply the acronym and map consistency from another source.
- It states durability as a promise but gives no mechanism beyond "logged to disk first"; see pg-docs-wal-intro, pg-docs-wal-reliability and sqlite-atomic-commit.
- PostgreSQL-specific syntax details (aborted state, AND CHAIN) are not universal across engines.
