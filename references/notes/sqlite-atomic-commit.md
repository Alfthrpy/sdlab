---
source: sqlite-atomic-commit
read_by: agent
date: 2026-12-12
sections_read: ["1 Introduction", "2 Hardware Assumptions", "3 Single File Commit (3.1-3.12)", "4 Rollback (4.1-4.6)", "5 Multi-file Commit (5.1-5.5, 5.6 only the heading)", "8 Testing Atomic Commit Behavior", "9 Things That Can Go Wrong (9.1-9.5)", "10 Future Directions", "7.6 Persistent Rollback Journals (partly)", "6 and 7 otherwise skimmed"]
---

# Notes: Atomic Commit In SQLite

> Notes are in English and in your own words. Read as raw HTML converted to text; the diagrams on the page are not in the text. The page describes SQLite's rollback-journal mode, not its WAL mode.

## Key points

- (1) Atomic commit means all of a transaction's changes happen or none do, even though real storage writes one sector at a time and a crash can interrupt it at any point. The article explains how SQLite creates the illusion of atomicity across crashes and power failures.
- (2) The design starts from explicit hardware assumptions: writes happen in sectors and are not necessarily atomic; the OS buffers and reorders writes; a flush call (fsync) is trusted to return only when everything for that file is on stable media; file deletion looks atomic to a process; the file size may be extended before the content arrives; bit-rot detection is the hardware's job.
- (3.2 to 3.4) Before changing anything, a connection takes a shared lock to read, then a reserved lock to signal intent to write. Only one writer can hold the reserved lock, while readers continue.
- (3.5 to 3.7) The core trick: save the old content of every page about to change into a separate rollback journal, and force that journal onto stable storage before the database file is touched. The journal header is written and flushed in a second step so a half-written journal is recognizable.
- (3.8 to 3.10) Only then is an exclusive lock taken (via a pending lock that stops new readers, to avoid starving the writer), pages are written into the database file, and that file is flushed too. These two flushes are the slow part of a commit.
- (3.11) The transaction commits at the instant the journal is deleted (or truncated, or its header zeroed). Before that moment a crash means "never happened" and after it means "fully happened"; the whole guarantee hangs on whether a file exists, and on deletion looking atomic.
- (4) Recovery: on the next open, a journal that is non-empty, has a valid header and no active writer is "hot". The reader takes an exclusive lock, copies the saved original pages back, restores the original file size, flushes, and deletes the journal, so the interrupted transaction disappears.
- (5) For a transaction across several attached database files, each has its own journal, and a separate super-journal file listing them decides the outcome: deleting the super-journal is the commit point. It is a small, single-machine version of the atomic-commit-across-participants problem, with no network.
- (8) The authors test by simulating power loss with a special file layer that can produce torn sectors, garbage pages and reordered writes at random points, then verify that the transaction is either fully present or fully absent. They say this found subtle bugs that code review had not.
- (9) Failure modes are mostly environmental, not logic bugs: broken file locking (notably on network file systems), flush calls that do not really flush, IDE controllers that report data on disk while it sits in a volatile cache, non-atomic deletes, garbage written by other processes, and someone deleting or renaming a hot journal after a crash.

## Citable numbers & facts

| Fact | Location | Context note |
| --- | --- | --- |
| Two flushes dominate commit time (journal flush and database flush) | 3.7, 3.10 | Why commit latency is bounded by storage sync speed |
| Commit point = journal file deleted | 3.11 | Optimizations: truncate or zero the header |
| Page last updated 2026-04-21 | page footer | Some wording is 3.5-era and outdated |

## Relevant to concepts

- `transactions-acid`: a complete, concrete atomicity and durability mechanism for a single node. Good for a "what actually happens at COMMIT" lesson and for the claim that durability costs real disk flushes.
- `distributed-transactions` (Unit 5): section 5's super-journal is a tiny analogue of a commit record that decides an all-or-nothing outcome across participants.

## Warnings

- Rollback-journal mode only; SQLite WAL mode uses a different mechanism and is not explained here (the page points to separate WAL docs, not read).
- Some statements are dated (sector-size history, remarks tied to a version 3.5 release). Teach the principle, not the version details.
- Public domain, but the course keeps rewrite-only; diagrams must be original.
