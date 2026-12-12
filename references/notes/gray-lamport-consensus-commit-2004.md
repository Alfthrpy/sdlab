---
source: gray-lamport-consensus-commit-2004
read_by: agent
date: 2026-12-12
sections_read: ["Abstract", "1 Introduction", "2 Transaction Commit", "3 Two-Phase Commit (3.1 to 3.3)", "4 Paxos Commit (not read)", "5 to 7 (not read)", "Appendix (not read)"]
---

# Notes: Consensus on Transaction Commit (Gray and Lamport, MSR-TR-2003-96)

> Notes are in English and in your own words. Read from the arXiv PDF (text layer) of version 1 (cs/0408036, submitted 2004-08-14; the paper itself is dated 1 January 2004, revised 19 April 2004). Only the sections listed as read were read; the Paxos Commit algorithm (section 4 onward) and the TLA+ appendix were skipped, so nothing below describes them beyond the abstract.

## Key points

- (1) A distributed transaction runs operations at several sites and ends with a request to commit or abort; it may commit only if every site is willing. The protocol that decides this is a transaction commit protocol. The classic one is Two-Phase Commit.
- (2) Participants are called resource managers (RMs). Each starts in working state, can abort on its own at any time before commit, or move to prepared when it is ready to commit. Safety rules: once committed or aborted an RM stays so, no two RMs disagree, and commit is only allowed after all RMs have been prepared.
- (2) Liveness: if the network stays healthy, all-prepared must lead to commit and any abort must lead to abort everywhere; and a non-blocking protocol makes progress whenever enough nodes work long enough. The authors note the FLP result forbids guaranteeing this in a purely asynchronous system with a fault, so progress is tied to timing assumptions.
- (3.1) In Two-Phase Commit a transaction manager (TM) coordinates. An RM that is ready sends Prepared to the TM; the TM asks the other RMs to prepare; once it has Prepared from all, it decides commit and tells everyone. The TM or an RM may abort early, in practice by timeout.
- (3.2) Cost in the normal case with N RMs: four message delays and 3N-1 messages (3N-3 if the TM shares a node with the first RM), plus three stable-storage writes (two if RMs prepare concurrently). The Prepare messages can be dropped in variants, at the cost of timing assumptions.
- (3.3) Weakness: if the TM fails after every RM has sent Prepared, the RMs cannot learn whether it decided commit or abort, so they block until the TM is repaired. Non-blocking variants exist but the authors say they lack a complete proven specification; that motivates their Paxos Commit.
- (Abstract) Paxos Commit replaces the single coordinator with 2F+1 coordinators and runs consensus on each participant's decision; Two-Phase Commit is its F = 0 special case. Not read in detail here.

## Citable numbers & facts

| Fact | Location | Context note |
| --- | --- | --- |
| 2PC normal case: 4 message delays, 3N-1 messages, 3 stable-storage writes (2 with concurrent prepare) | 3.2 | N = number of RMs; counts exclude optimizations in real systems |
| 2PC blocks if the TM fails after all RMs are prepared | 3.3 | Core reason systems avoid 2PC across unreliable boundaries |

## Relevant to concepts

- `distributed-transactions`: clear free statement of what two-phase commit is, what it costs, and why a coordinator failure blocks participants.
- `consensus`: link between atomic commit and consensus (abstract and introduction only).
- `consistency-models`: atomic commit as an agreement problem.

## Warnings

- Paper, 2004, written by the people who defined the area; the formal parts (TLA+) are skipped, and section 4 needs Paxos knowledge. For a beginner, only sections 2 and 3 are usable.
- This is the arXiv copy of a Microsoft Research technical report; the arXiv page states only an assumed non-exclusive arXiv distribution license, so the content is all rights reserved. Whether and where it was later published in a journal was not verified here.
- Written for abstract RM and TM processes, not for any specific database; the PostgreSQL side is in pg-docs-prepare-transaction.
