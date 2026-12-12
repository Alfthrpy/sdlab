---
source: flp-impossibility-1985
read_by: agent
date: 2026-12-12
sections_read: ["Abstract", "1 Introduction", "2 Consensus Protocols", "3 Main Result (Lemmas 1-3, Theorem 1)", "4 Initially Dead Processes (Theorem 2)", "5 Conclusion", "References"]
---

# Notes: Impossibility of Distributed Consensus with One Faulty Process (Fischer, Lynch, Paterson, JACM 1985)

> Notes are in English and in your own words. Read in full from the PDF text layer (course-hosted scan, 9 pages, JACM 32(2), pp. 374-382). The proof was followed for its structure, not checked line by line.

## Key points

- (Abstract, 1) The problem: a group of processes, some possibly unreliable, must agree on one bit. The main result is that in a fully asynchronous system no protocol can always reach a decision if even one process may crash; every protocol has some possible run that never terminates. The authors contrast this with the synchronous Byzantine generals setting, where solutions are known.
- (1, motivation) The practical form is the transaction commit problem: all database managers involved in a transaction must agree to install or discard its results, and the same decision everywhere is needed for consistency. With perfectly reliable processes and network this is easy; real systems have crashes, partitions, and lost or duplicated messages.
- (1, assumptions) The model is deliberately strong so the result is widely applicable: no bounds on relative process speeds or message delay, no synchronized clocks so no timeouts, and no way to detect a dead process, so a dead process cannot be told apart from a very slow one. The messages themselves are assumed to be delivered reliably and exactly once, only unboundedly late and possibly out of order. Even the weak requirement (some process eventually decides, and no two decisions differ) cannot be met.
- (1, last paragraph) The authors note that existing commit protocols all have a "window of vulnerability" in which one slow or inaccessible process can make everyone wait forever, and their result shows every commit protocol must have such a window.
- (2) Formalism: processes are state machines with a one-bit input and a write-once output; a message buffer holds sent but undelivered messages; a configuration is all process states plus the buffer; a run is a sequence of steps; a process is correct if it takes infinitely many steps. Lemma 1 says steps of disjoint sets of processes commute.
- (3) Proof idea: call a configuration bivalent if both decisions are still reachable. Lemma 2: some initial configuration is bivalent (otherwise neighbors differing in one input would force a contradiction). Lemma 3: from any bivalent configuration, delaying any one pending event still allows reaching a bivalent configuration. By repeatedly choosing the process with the oldest turn and applying the pending message in a way that stays bivalent, the adversary builds an infinite fair run in which no decision is ever made.
- (4) Contrast: if no process dies during the run and a majority is alive from the start, a two-stage protocol does reach agreement; the impossibility depends on a crash at an unlucky moment.
- (5) Conclusion: the result does not say consensus can never be solved in practice; it motivates models with more realistic timing assumptions or weaker termination requirements (for example, termination with probability 1), and later work followed both lines.

## Citable numbers & facts

| Fact | Location | Context note |
| --- | --- | --- |
| Asynchronous, one crash allowed: no protocol is totally correct | Theorem 1 | Reliable message delivery is assumed |
| With a majority alive initially and no crash during the run, consensus is possible | Theorem 2 | Section 4 |
| Journal of the ACM 32(2), April 1985, pp. 374-382 | first page | First presented at PODS, March 1983 |

## Relevant to concepts

- Unit 5 consensus and the lead-in to why timeouts, leader election and Raft/Paxos assume partial synchrony or randomness: the result explains why "just wait for the other node" cannot be a complete answer, and why a slow node and a dead node are indistinguishable.
- `distributed-transactions`: blocking in two-phase commit as a concrete instance of the commit window of vulnerability (also in gray-lamport-consensus-commit-2004).

## Warnings

- Do not present it as "consensus is impossible"; it says deterministic termination is impossible in a fully asynchronous model with one crash. Practical systems circumvent it with timeouts (partial synchrony), randomization or leader-based protocols that may not terminate during bad periods.
- Formal and abstract; only the introduction, the assumptions and the conclusion are readable for beginners.
- Copy hosted on a university course page; ACM keeps the copyright (fee-free copying notice on page 1).
