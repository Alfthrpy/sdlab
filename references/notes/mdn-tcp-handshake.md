---
source: mdn-tcp-handshake
read_by: agent
date: 2026-12-12
sections_read: ["TCP handshake (whole glossary page)"]
---

# Notes: TCP handshake (MDN Glossary)

> Notes are in English and in your own words. The page is one short glossary entry, read in full from raw HTML converted to text.

## Key points

- (page body) Opening a TCP connection takes three messages. The client sends SYN, the server answers SYN-ACK, the client replies ACK; after the server receives that ACK the connection exists. Its purpose is to let both sides settle connection parameters before any application data, such as an HTTP request, flows.
- (page body) In a secure web request the order is DNS lookup first, then the TCP handshake, then the TLS handshake. This is the only place on the page that ties TCP into the larger request path.
- (page body) Closing is a four-message exchange: each side sends its own FIN and gets an ACK for it, independently. Once the first FIN has gone out, only one direction is shut, so the peer can keep transmitting until it closes too, such as a server still delivering the tail of a response.

## Citable numbers & facts

| Fact | Location | Context note |
| --- | --- | --- |
| 3 messages to open (SYN, SYN-ACK, ACK), 4 to close (FIN/ACK each way) | page body | No timing or round-trip figures given |

## Relevant to concepts

- `dns-networking-basics`: beginner-level statement of what the TCP handshake is and where it sits between DNS and TLS.
- `connection-pooling`: motivates why reusing a connection avoids repeating the handshake (the page itself does not discuss reuse; see mdn-http-connection-management).

## Warnings

- Very short. It does not say that the handshake costs a network round trip before the first request byte, nor mention sequence numbers, TIME_WAIT, or timeouts; use rfc-9293-tcp (sections 3.5 and 3.6) for those.
- Community glossary entry; no author named.
