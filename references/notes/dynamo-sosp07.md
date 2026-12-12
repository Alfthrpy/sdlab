---
source: dynamo-sosp07
read_by: agent
date: 2026-12-12
sections_read: ["Abstract", "1 Introduction", "4.2 Partitioning Algorithm", "4.3 Replication (skimmed)", "4.4 Data Versioning (full, P1-076)", "4.5 Execution of get() and put() (read for the vector-clock and R/W parts, P1-076)", "6.1-6.2 (N,R,W) experience", "6.2 partitioning strategies (skimmed)", "6.3 Divergent Versions (P1-076)"]
---

# Notes: Dynamo: Amazon's Highly Available Key-value Store (SOSP 2007)

> Notes are in English and in your own words. Read via text extraction of the PDF (pdftotext on the PDF at the registered URL, raw text, 2026-12-12); section numbers follow the paper's headings. Sections 4.4 (vector clocks) and 6.3 were read in full in P1-076. Hinted handoff and Merkle trees (4.6-4.7) were only seen as headings and are still unread.

## Key points

- (Abstract, 1) The design deliberately gives up consistency under some failures to keep writes always available; conflicts are resolved with versioning and help from the application. The motivating example is a shopping cart that must always accept additions.
- (4.2) Partitioning uses consistent hashing: the hash output space is a ring, each node sits at a point, and a key belongs to the first node clockwise. A node joining or leaving affects only its neighbours.
- (4.2) Plain consistent hashing has two flaws: random node positions give uneven load, and it ignores differences in machine power. The fix is virtual nodes: each physical node takes many positions ("tokens"), which spreads a failed node's load over many others.
- (4.3, 6) Each key is stored on N replicas; a read waits for R and a write waits for W responses. Raising W shrinks the window where data may be lost but makes writes fail more often when nodes are down. The common configuration was (3,2,2).
- (4.4) Every update creates a new immutable version. Usually a new version simply replaces the old one ("syntactic reconciliation"). When failures plus concurrent writes make versions branch, the system cannot merge them and the client has to ("semantic reconciliation"); the shopping-cart merge never loses an add, but a deleted item can reappear.
- (4.4) A vector clock is a list of (node, counter) pairs attached to each version of each object. Comparing two clocks tells whether one version is an ancestor of the other (every counter in the first is less than or equal to the matching counter in the second, so the older one can be dropped) or whether they are on parallel branches that need reconciliation.
- (4.4, Figure 3) Worked example: node Sx handles two writes (clock [(Sx,1)] then [(Sx,2)]); a later write by Sy gives [(Sx,2),(Sy,1)] (D3); a different client updates D2 via Sz giving [(Sx,2),(Sz,1)] (D4). D3 and D4 are concurrent, so both are kept and returned on a read. A client that reads both and writes a merged value through Sx produces [(Sx,3),(Sy,1),(Sz,1)] (D5), which supersedes both.
- (4.4, 4.5) The vector clock travels to the client as an opaque "context" returned by a read and passed back on the next write, which is how the system knows which version the client was updating. A read that finds causally unrelated versions returns all of them (the leaves) with their context.
- (4.4) The clock can grow when writes are coordinated by nodes outside the top N of the preference list (during partitions or failures). Dynamo bounds it by storing a timestamp next to each pair and dropping the oldest pair once the clock passes a threshold (10 given as an example). The authors admit this can blur ancestor relations but say it had not shown up as a problem in production.
- (6.3) Divergent versions arise from failures and also from many concurrent writers on one item; reconciling them costs the application, so the aim is to keep them rare. In a 24-hour profile of the shopping cart, almost all requests saw exactly one version.
- (6.2) Later experience led to a different partitioning strategy with equal-sized fixed partitions, because random token ranges made bootstrap slow (up to about a day in busy periods), forced Merkle tree recalculation, and made snapshots hard.

## Citable numbers & facts

| Fact | Location | Context note |
| --- | --- | --- |
| Common (N,R,W) = (3,2,2) | 6.1 | Quorum overlap when R + W > N |
| Bootstrap sometimes took almost a day during busy season | 6.2 | Motivates fixed-size partitions |
| Clock truncation threshold of 10 (node, counter) pairs given as an example | 4.4 | "say 10" in the text; not a claimed production constant |
| 24-hour shopping-cart profile: 99.94% of requests saw one version; the paper prints 0.00057%, 0.00047% and 0.00009% for 2, 3 and 4 versions | 6.3 | The printed percentages do not add up to 100% (they sum to about 99.941%); check the PDF before quoting the small ones |

## Relevant to concepts

- `consistent-hashing`: ring, virtual nodes, minimal data movement.
- `leaderless-replication`: N/R/W quorum and tunable consistency.
- `rebalancing`: why fixed partitions beat random token ranges.
- `vector-clocks`, `conflict-resolution`: sections 4.4 and 6.3 are the primary-source walkthrough (the example in Figure 3 is a good basis for an original diagram). Pair with `riak-docs-causal-context` for a more explanatory text.

## Warnings

- 2007 system, since superseded in practice by DynamoDB (a different service). Do not present the paper's design as how DynamoDB works today.
- (4.4) The paper describes vector clocks only informally; the citation attached to them (its reference [12]) is Lamport's 1978 paper, which is registered as `lamport-time-clocks-1978`. No formal definition or proof of the vector-clock comparison is given here.
- Copyright ACM 2007; the free PDF is hosted by an author's site. Rewrite only.
