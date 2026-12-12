---
source: pg-docs-wal-intro
read_by: agent
date: 2026-12-12
sections_read: ["28.3 Write-Ahead Logging (WAL) (whole page)"]
---

# Notes: PostgreSQL 19 Documentation, 28.3. Write-Ahead Logging (WAL)

> Notes are in English and in your own words. Whole page read from raw HTML converted to text (PostgreSQL 19, current on 2026-12-12).

## Key points

- (28.3, first paragraph) The rule is an ordering rule: a change may be written into the table and index files only after a log record describing it has been forced to stable storage. Because of that ordering the database does not have to flush every modified data page at each commit.
- (28.3, first paragraph) After a crash, changes that were logged but not yet applied to data files are replayed from the log. The page calls this roll-forward recovery (REDO).
- (28.3, tip) Because the log rebuilds the files after a crash, the database does not rely on a journaling file system for safety; the journal can even cost performance. Journaling does speed up boot after a crash.
- (28.3, second paragraph) Efficiency argument: commit only needs the sequential log file flushed, not every changed data file, so there are far fewer and cheaper disk writes, especially for many small transactions that touch scattered places. One flush can also commit several transactions that arrive together.
- (28.3, last paragraph) The same log makes online backups and point-in-time recovery possible: restore an old physical backup and replay the archived log up to a chosen moment. The backup need not be an instant snapshot, because replaying the log repairs inconsistencies from the copy period.

## Citable numbers & facts

| Fact | Location | Context note |
| --- | --- | --- |
| Only the WAL needs flushing at commit; data pages can be written later | 28.3 | The core durability trick |
| One fsync of the WAL can commit many concurrent transactions | 28.3 | Group commit idea; see pg-docs-wal-async-commit for commit_delay |

## Relevant to concepts

- `transactions-acid`: durability mechanism in one page (log first, replay after crash). Pairs with the single-file/rollback view in sqlite-atomic-commit to show two different designs for the same guarantee.
- Backups and recovery (Unit 0/3 material): WAL as the basis for PITR, with pg-docs-backup-restore.

## Warnings

- Very short and conceptual: no record format, no checkpoint explanation, no numbers. It simply refers readers to textbooks on transaction processing for the full treatment.
- Hardware caches below the fsync call can break the promise; see pg-docs-wal-reliability.
