---
source: pg-docs-wal-reliability
read_by: agent
date: 2026-12-12
sections_read: ["28.1 Reliability (whole page; operating-system specific commands skipped)"]
---

# Notes: PostgreSQL 19 Documentation, 28.1. Reliability

> Notes are in English and in your own words. Whole page read from raw HTML converted to text (PostgreSQL 19, current on 2026-12-12).

## Key points

- (28.1, opening) The target: everything a committed transaction wrote sits in non-volatile storage that survives power loss, an OS crash or hardware failure (except loss of the storage itself). Even if the machine is destroyed, surviving disks moved elsewhere still hold every committed transaction.
- (28.1, caching layers) Getting bytes onto the platter is harder than it looks because there are several caches in between: the operating system buffer cache, a RAID or controller cache, and the drive's own cache. Operating systems offer a "force to disk" call, and the database uses it.
- (28.1, controller and drive caches) A write-back cache acknowledges a write before it reaches durable media; if it is volatile, power loss drops the data. Controller cards with a battery unit keep the cache alive through a power cut. Consumer drives and many SSDs often have volatile write-back caches, and some do not honor flush commands by default.
- (28.1, responsibility) The OS cannot confirm that data reached truly durable storage; the administrator must choose hardware and settings so that flushes mean what they say, and can test the I/O stack with the tools the page names.
- (28.1, torn pages) A database page is larger than a disk sector, so a power failure can leave a page half-written. The database therefore sometimes logs a full copy of a page to the WAL before modifying it, so a damaged page can be restored during recovery. A file system that prevents partial writes lets this be switched off.
- (28.1, checksums) Every WAL record has a CRC-32C check, and data pages carry checksums unless disabled, so garbage produced by faulty hardware can be noticed. Some internal structures and temporary files are not checksummed. The database assumes ECC memory.

## Citable numbers & facts

| Fact | Location | Context note |
| --- | --- | --- |
| Typical page write is 8192 bytes, 16 sectors of 512 bytes | 28.1 | Why torn pages exist |
| WAL records use CRC-32C; data pages checksummed by default | 28.1 | Version-dependent default; confirmed on the PostgreSQL 19 page |

## Relevant to concepts

- `transactions-acid`: why "durable" depends on fsync and on honest hardware, not just on a log file; a good source for a misconception such as "COMMIT returned, so it is on disk no matter what".

## Warnings

- Written for database administrators; the OS-specific commands (Linux, FreeBSD, Solaris, Windows, macOS) are version-dependent and not needed for the course.
- It asserts that many SSDs ignore flush commands "by default"; treat as a caution, not a measurement (no data is given).
