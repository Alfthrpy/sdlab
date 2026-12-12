---
source: pg-docs-wal-async-commit
read_by: agent
date: 2026-12-12
sections_read: ["28.4 Asynchronous Commit (whole page)"]
---

# Notes: PostgreSQL 19 Documentation, 28.4. Asynchronous Commit

> Notes are in English and in your own words. Whole page read from raw HTML converted to text (PostgreSQL 19, current on 2026-12-12).

## Key points

- (28.4, opening) Asynchronous commit lets a transaction finish faster in exchange for possibly losing the most recent commits if the server crashes. For many workloads that is acceptable.
- (28.4, normal behavior) By default commit is synchronous: success is reported to the client only after the transaction's WAL records are flushed to permanent storage, so an acknowledged commit survives an immediate crash. For short transactions, that wait dominates total time.
- (28.4, risk) In asynchronous mode success is reported before the flush, leaving a window in which an acknowledged transaction can vanish. The page warns against it when the client will act on the result outside the database (the example is a cash machine dispensing money) and calls event logging a fine use.
- (28.4, what is lost) The loss is of the last few transactions, not corruption: recovery replays the WAL up to the last flushed record, and because replay is in commit order a later transaction can never survive while an earlier one it depends on is lost.
- (28.4, control) The choice is per transaction through the synchronous_commit setting, so both kinds can run side by side. Some commands, such as DROP TABLE and the two-phase-commit commands, are always synchronous.
- (28.4, window size) A background WAL writer flushes on a timer, so the worst-case window is about three times the wal_writer_delay setting. An immediate-mode shutdown counts as a crash and loses unflushed asynchronous commits.
- (28.4, comparisons) Turning off the fsync setting is different: it affects every transaction and can corrupt the database after an OS or hardware crash. Asynchronous commit gives much of the speed-up without that risk. The commit_delay setting is still a synchronous method; it waits briefly so one flush can serve several committing transactions.

## Citable numbers & facts

| Fact | Location | Context note |
| --- | --- | --- |
| Max risk window about 3 times wal_writer_delay | 28.4 | The setting's default value is not on this page |
| Loss = latest transactions, no corruption | 28.4 | Contrast with fsync = off |

## Relevant to concepts

- `transactions-acid`: durability is a dial, not a switch; shows the latency price of the strict guarantee and a legitimate case for relaxing it (logs, events), and a case where it must not be relaxed (money).

## Warnings

- PostgreSQL settings only. Other engines (MySQL's flush-at-commit setting, Redis AOF modes) have analogous but differently named knobs; this page does not cover them.
