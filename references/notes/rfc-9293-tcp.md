---
source: rfc-9293-tcp
read_by: agent
date: 2026-12-12
sections_read: ["3.5 Establishing a Connection (3.5 intro, Figures 6 to 8)", "3.5.1 half-open paragraph", "3.6 Closing a Connection", "3.6.1 Half-Closed Connections", "3.4.1 first paragraph (connection reuse and TIME-WAIT)"]
---

# Notes: RFC 9293, Transmission Control Protocol (TCP)

> Notes are in English and in your own words. Read from the raw RFC HTML text. The document is long (about 200 pages as text); only the sections listed were read. Sections on state machine detail, flow and congestion control, options, and the appendices were not read.

## Key points

- (3.5) Connection setup is the three-way handshake. In the basic example (Figure 6) peer A sends a SYN with an initial sequence number, peer B replies with a SYN that also acknowledges A's number, and A sends an ACK; Data can follow straight away (line 5 of the figure). Each peer moves through SYN-SENT or SYN-RECEIVED to ESTABLISHED.
- (3.5) Simultaneous open (both peers sending SYN at once) must also work and still ends in ESTABLISHED on both sides (Figure 7).
- (3.5) The stated main reason for using three messages is to stop old duplicate connection requests from creating a false connection; a reset segment lets a peer reject a stale SYN (Figure 8 walks through this).
- (3.5.1 start) A connection is "half-open" if one side has gone away (crash, reboot) without the other noticing; the next send from the surviving side draws a reset.
- (3.6) Closing is a separate exchange: CLOSE means "I have no more data to send", the closer sends a FIN, the other side acknowledges it and sends its own FIN once its application closes. Figure 12 shows the normal close and Figure 13 a simultaneous close. An abort uses RST and drops state immediately.
- (3.6.1) Because each direction closes independently, a connection can be half-closed and still carry data one way.
- (3.6.1) The side that closes actively must keep the connection in TIME-WAIT for twice the maximum segment lifetime; a new SYN from the same peer may reopen it directly only under conditions on the initial sequence number. A modern timestamp-based refinement exists to help busy servers.
- (3.4.1) Connections identified by the same address pair can be reused as new "incarnations"; TIME-WAIT is what limits how fast this can happen so old segments are not confused with new ones.

## Citable numbers & facts

| Fact | Location | Context note |
| --- | --- | --- |
| Handshake: SYN, SYN+ACK, ACK (three segments) | 3.5, Figure 6 | Example sequence numbers 100 and 300 are illustrative |
| TIME-WAIT lasts 2 x MSL (maximum segment lifetime) | 3.6.1 | The RFC gives no fixed seconds figure in the part read |

## Relevant to concepts

- `dns-networking-basics`: authoritative description of what the handshake is.
- `connection-pooling`: TIME-WAIT and the rate limit on reusing the same address pair explain why churning short-lived connections is costly on busy servers.

## Warnings

- Specification language (MUST / SHOULD with numbered requirement tags); too dense as a first read. Pair with mdn-tcp-handshake.
- It does not state latency figures: it counts messages, not round-trip times.
- Copyright IETF Trust, all rights reserved, subject to BCP 78 and legal provisions; code components under revised BSD.
