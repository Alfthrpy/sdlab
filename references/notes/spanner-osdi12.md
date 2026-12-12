---
source: spanner-osdi12
read_by: agent
date: 2026-12-12
sections_read: ["Abstract", "1 Introduction (first half)", "3 TrueTime (full)", "4.1 Timestamp Management incl. 4.1.1-4.1.4 (full)", "4.2.1 Read-Write Transactions (full)", "4.2.2 Read-Only Transactions (full)", "4.2.3 Schema-Change Transactions (full)", "4.2.4 Refinements (full)", "5 Evaluation: 5.1 Microbenchmarks, 5.2 Availability, 5.3 TrueTime (full)", "6 Related Work (skimmed)", "7 Future Work (TrueTime-related part)"]
---

# Notes: Spanner: Google's Globally-Distributed Database (OSDI '12)

> Notes are in English and in your own words. Read on 2026-12-12 through raw text extraction (pdftotext) of the PDF linked from the USENIX presentation page, osdi12-final-16.pdf, 14 pages. The extraction drops the Greek epsilon symbol, so where the paper writes the uncertainty bound it appears as a blank; the meaning is clear from context. Not read: section 2 (implementation, directories, data model), 5.4 (F1 case study), appendix A (how leader-lease disjointness is enforced), and the proof details beyond the short one in 4.1.2.

## Key points

- (Abstract, 3) The distinctive idea is a clock API that admits uncertainty. Instead of returning one instant, TrueTime returns an interval that is guaranteed to contain the real current time. Everything else (external consistency, lock-free reads, atomic schema changes) is built on that guarantee.
- (3, Table 1) Three calls: now() returns an interval [earliest, latest]; after(t) is true only when t has definitely passed; before(t) is true only when t has definitely not arrived yet. The uncertainty is written as epsilon, half the interval width.
- (3) Time comes from two kinds of reference, GPS receivers and atomic clocks, because they fail in different, uncorrelated ways (GPS: antenna, radio interference, spoofing, leap-second bugs; atomic clocks: slow drift). Each datacenter has several time masters (most with GPS, the rest with atomic clocks, called "Armageddon" masters); every machine runs a daemon that polls several masters, throws out outliers with a variant of Marzullo's algorithm, and between polls widens its advertised uncertainty at a worst-case drift rate.
- (3) In production the uncertainty is a sawtooth: it grows between polls and drops after each poll, typically from about 1 ms to 7 ms, so the average bound is about 4 ms. Poll interval 30 s; assumed drift 200 microseconds per second. Failures (time-master outage, overloaded machine or link) can cause spikes.
- (4.1.2) Commit timestamps obey an external-consistency rule: if transaction T2 starts after T1 has committed (in real time), then T2's timestamp must be larger. Two rules give this. Start: the coordinator picks a commit timestamp at least as large as the latest end of now() taken after the commit request arrived. Commit wait: the coordinator does not let anyone see the data until after(timestamp) is true, i.e. until the chosen timestamp is certainly in the past. The paper gives a short proof chain that these two rules force s1 < s2.
- (4.2.1) Read-write transactions use two-phase locking and wound-wait for deadlock avoidance; writes are buffered at the client; the client drives two-phase commit across Paxos groups; the coordinator leader picks the commit timestamp (at least every participant's prepare timestamp, above now().latest, above anything it assigned earlier), logs the commit through Paxos, and waits out the commit wait before replying or applying. Since the timestamp was based on now().latest and then waited until it is past, the wait is at least about twice the uncertainty; it overlaps with the Paxos replication round trip, so it costs little extra.
- (4.1.1) Leadership in each Paxos group uses timed leases (10 seconds by default). The system relies on lease intervals of different leaders never overlapping, and a leader must wait until after(its highest used timestamp) before abdicating. This is a lease-plus-bounded-clocks design, compare with Chubby sessions in `chubby-lock-service`.
- (4.1.3, 4.1.4, 4.2.2) Each replica tracks a "safe time", the highest timestamp up to which it is fully up to date; a snapshot read at timestamp t can be served by any replica whose safe time is at least t, otherwise it waits. Read-only transactions take no locks: pick a read timestamp (simplest is now().latest; for a single Paxos group, the last committed write's timestamp) and read there. Reads in the past never block writes.
- (4.2.3) Schema changes are done as a transaction assigned a timestamp in the future; operations with earlier timestamps proceed, later ones wait behind it. The paper says this would be meaningless without TrueTime.
- (4.2.4) Refinement: one prepared (not yet committed) transaction would stall safe time for all reads, so safe time is tracked per key range; an idle Paxos group advances its safe time by promises about future timestamps, by default every 8 seconds.
- (5.1) From the one-replica experiments (one of them with commit wait disabled) the paper concludes that commit wait is roughly 5 ms and Paxos latency roughly 9 ms. Latency stays about the same as replicas go from 1 to 5, because replicas answer in parallel and a quorum is less sensitive to one slow replica.
- (5.2) Availability experiment: killing a non-leader zone had no effect on reads; killing the leader zone without warning dropped throughput almost to zero until leases expired and new leaders were elected, about 10 seconds, which is exactly the lease length. Shorter leases would help availability but cost renewal traffic.
- (5.3, Figure 6) The authors say clock faults were rare compared with other hardware faults (bad CPUs about six times more common than bad clocks). Measured uncertainty at polling time was mostly small; tail spikes came from network congestion and from shutting down two time masters for maintenance.
- (7) The authors expect uncertainty to matter more for applications replicated across nearby datacenters and see no obstacle to getting it below 1 ms.

## Citable numbers & facts

| Fact | Location | Context note |
| --- | --- | --- |
| Uncertainty typically a sawtooth of about 1 to 7 ms, about 4 ms on average | 3 | Production figure from 2012; poll interval 30 s, drift assumption 200 microseconds per second |
| Expected commit wait is at least twice the average uncertainty | 4.2.1 | Overlapped with Paxos communication |
| Commit wait about 5 ms, Paxos latency about 9 ms (1-replica experiment) | 5.1 | Benchmark on timeshared machines, nearby datacenters |
| Paxos leader leases 10 seconds by default | 4.1.1 | Same number explains the roughly 10 s recovery in 5.2 |
| Bad CPUs were about 6 times more likely than bad clocks | 5.3 | Authors' machine statistics |
| Idle Paxos group advances safe time every 8 s by default | 4.2.4 | Affects staleness of reads served by idle replicas |

## Relevant to concepts

- `truetime`, `external-consistency`, `commit-wait`: sections 3 and 4.1.2 are the core; a lesson can explain commit wait as "wait until the timestamp is certainly in the past, so a later transaction anywhere gets a larger timestamp".
- `clock-uncertainty`, `physical-clocks-vs-logical-clocks`: contrast with logical clocks (`lamport-time-clocks-1978`) and hybrid clocks (`kulkarni-hybrid-logical-clocks`); Spanner pays latency (waiting) to turn clock error bounds into ordering.
- `leader-leases`: 4.1.1 and 5.2 show why lease length decides failover time.
- `consistency-models`: the paper's "external consistency" is the same real-time constraint Jepsen calls strict serializability (see `jepsen-strong-serializable`); say so with care, the paper uses its own term.

## Warnings

- 2012 numbers and hardware (GPS and atomic clocks in Google datacenters). Cloud Spanner today is a product; do not present these numbers as its current behavior.
- Most of the machinery (two-phase commit across Paxos groups, safe time) is dense for beginners; a lesson should limit itself to the idea of interval time and commit wait.
- Paper says it leaves the TrueTime implementation details to another paper, so section 3 is only a sketch.
- Copyright: the PDF carries no license text (the USENIX page only says papers are open access), so rewrite only.
