---
source: zookeeper-docs-internals
read_by: agent
date: 2026-12-12
sections_read: ["Atomic Broadcast: Guarantees, Properties, and Definitions", "Leader Activation", "Active Messaging", "Summary", "Comparisons", "Consistency Guarantees", "Quorums", "Logging (heading only)"]
---

# Notes: ZooKeeper Internals (Apache ZooKeeper 3.10 documentation), the Zab protocol

> Notes are in English and in your own words. Read on 2026-12-12 as raw HTML fetched with curl and converted to text; the whole page (about 18,000 characters) was read except the Logging and developer-guideline parts, which are not relevant. The page never uses the name "Zab"; it calls the protocol the ZooKeeper atomic messaging system, and the name Zab comes from the paper (not opened, see the gap in the registry notes). This page is the official, short description of how ZooKeeper keeps its servers in sync.

## Key points

- (Atomic Broadcast, Guarantees) The messaging layer promises three things: reliable delivery (if one server delivers a message, all eventually do), total order (every server delivers messages in the same order), and causal order (a message sent after another was delivered by the sender is ordered after it).
- (Guarantees) It assumes point-to-point ordered channels between servers and gets them from TCP: data arrives in order, and nothing arrives after a channel is closed. Timeouts are used only for liveness; the page says that if timeouts misbehave (for example clock skew) the system may hang but will not break its guarantees. It cites FLP as the reason timeouts are unavoidable.
- (Guarantees) Vocabulary: a packet is bytes on a channel, a proposal is a unit of agreement exchanged with a quorum, a message is the payload broadcast to all servers and put inside a proposal. Some proposals (the NEW_LEADER one) carry no message.
- (Guarantees) Every proposal gets a transaction id, the zxid, which is the order. A proposal is committed once a quorum has acknowledged it, where "acknowledged" means written to persistent storage. A quorum is a majority (n/2 + 1), so any two quorums share at least one server.
- (Guarantees) The zxid is 64 bits: the high 32 are the epoch (it changes with every new leader), the low 32 a counter that the leader increments per proposal. Because activation guarantees one leader per epoch, zxids are unique.
- (Leader Activation) Two phases exist: leader activation (a new leader establishes the correct state and gets ready) and active messaging (the leader proposes and coordinates delivery). The protocol treats the stream of proposals as a whole rather than one proposal at a time, which simplifies it.
- (Leader Activation) Election itself (FastLeaderElection in practice) can be any method as long as the elected leader has seen the highest zxid among the followers. A quorum committing to follow it is only needed with high probability, and is rechecked afterwards; if quorum is lost during activation, the servers abandon it and elect again.
- (Leader Activation) The new leader syncs each follower by sending missing proposals, or a full snapshot if the follower is too far behind. A follower may hold proposals the new leader never saw; those cannot have been committed (a committed proposal is stored on a quorum, and a quorum elected a leader that lacked them), so the leader tells the follower to discard them.
- (Leader Activation) The leader starts a new epoch from the highest epoch it has seen plus one, with the counter at zero. After syncing followers it proposes NEW_LEADER; only once that is committed (quorum ACKed) does the leader go active and accept new proposals. A follower ACKs a NEW_LEADER with a given zxid from only one server. If the election was wrong and no quorum follows, NEW_LEADER never commits and everyone times out back to election.
- (Active Messaging) After activation, no other leader can emerge while this one keeps quorum. The flow resembles two-phase commit without aborts: the leader sends proposals to all followers in the same order, followers write and ACK in order, the leader sends COMMIT once a quorum has ACKed, and followers deliver in commit order. FIFO channels make all of this in-order for free.
- (Summary) Why it is safe: zxids are unique so two values are never proposed for the same one; followers record and commit in order; each follower follows one leader at a time; a new leader has seen every committed proposal because it has the highest zxid among a quorum; uncommitted proposals from an older epoch that it did see are committed by the new leader before it becomes active.
- (Comparisons) The authors say it is not simply Multi-Paxos, because Multi-Paxos needs something to guarantee a single coordinator, whereas here leader activation repairs the situation when an old leader still thinks it leads. They also say active messaging looks like Paxos phase 2 or two-phase commit, but with cross-proposal ordering requirements, so strict FIFO is essential, and epochs let a new leader skip blocks of uncommitted proposals.
- (Consistency Guarantees) Writes are linearizable; reads are served locally by whichever server the client is connected to, so they can be stale, but they are sequentially consistent (each client sees a single order that respects its own operation order). The page names the combination ordered sequential consistency and places it between sequential consistency and linearizability. A sync before a read helps but is not a quorum operation; for a guaranteed fresh read, do a write first.
- (Consistency Guarantees) Corner case the page states openly: if the TCP connection timeout is shorter than syncLimit times tickTime, two servers could briefly both believe they are leader, and a sync served by the stale one could return stale data. It calls this unlikely.
- (Quorums) Majorities are the default, but the only property needed is that quorums pairwise intersect, so weighted votes and hierarchical group-based quorums can be configured. Example given: 9 servers in 3 groups of equal weight can form quorums of size 4.

## Citable numbers & facts

| Fact | Location | Context note |
| --- | --- | --- |
| zxid is 64 bits: 32-bit epoch, 32-bit counter | Guarantees, Properties, and Definitions | Epoch changes with every new leader |
| Quorum size n/2 + 1 (majority) by default | Guarantees; Quorums | Weighted and hierarchical quorums are configurable |
| 9 servers in 3 equal groups can form a quorum of 4 | Quorums | Hierarchical-quorum example |
| Leader goes active only after NEW_LEADER is committed | Leader Activation | Rule list in that section |

## Relevant to concepts

- `leader-election`, `leader-epochs` / `fencing-tokens`: epoch in the zxid is the same idea as a fencing generation number; a new epoch makes older leaders' proposals unusable.
- `consensus-basics`, `quorum`: majority intersection, commit on quorum ACK.
- `total-order-broadcast`: reliable, total and causal order delivery as the contract.
- `consistency-models`: ZooKeeper as a concrete system with linearizable writes and sequentially consistent (stale-able) reads; combine with `zookeeper-atc-paper` (2.3) and `jepsen-linearizable`.
- `split-brain`: the stale-leader corner case in Consistency Guarantees.

## Warnings

- This is the 3.10 page (the `/current/` alias moved from 3.9 to 3.10 and the old `zookeeperInternals.html` address returns 404 under `/current/`). The URL layout changed, so the registered URL may move again; pin a version if citing.
- The page describes the design in two phases (leader activation, active messaging) and gives only a short argument for safety, not a proof. The Zab paper was not opened, so do not attribute its terminology or its phase breakdown to this page or to these notes.
- The page's wording of the guarantees is informal. For precise definitions use the paper (not opened) or Jepsen.
- License: the page has no footer text. The apache/zookeeper repository, which holds the page source, is under the Apache License 2.0 (LICENSE.txt opened 2026-12-12), while the zookeeper.apache.org site footer says "All rights reserved" (ASF boilerplate). Recorded as Apache-2.0 with usage rewrite-only to stay conservative.
