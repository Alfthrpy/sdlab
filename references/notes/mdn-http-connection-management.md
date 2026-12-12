---
source: mdn-http-connection-management
read_by: agent
date: 2026-12-12
sections_read: ["intro", "Short-lived connections", "Persistent connections", "HTTP pipelining", "Domain sharding", "Conclusion"]
---

# Notes: Connection management in HTTP/1.x (MDN)

> Notes are in English and in your own words. Whole page read from raw HTML converted to text.

## Key points

- (intro) HTTP/1.x has three models of using the underlying TCP connection: a new connection per request, persistent connections, and pipelining. HTTP/2 adds further models (not covered).
- (intro) Connection management is hop-by-hop: the model between a client and its first proxy can differ from the one between the proxy and the origin, and the Connection and Keep-Alive headers are meant for a single hop.
- (Short-lived connections) The original model: every request pays for a fresh TCP handshake, requests are serialized, and a brand-new connection starts "cold" so it cannot use TCP's adaptive speed-up. Default in HTTP/1.0; in HTTP/1.1 only when the Connection header says close.
- (Persistent connections) A connection that stays open for a while and carries several requests, saving the handshake and keeping TCP warm. Idle ones are closed after a timeout, optionally hinted by Keep-Alive. Downsides: idle connections still use server resources and make flooding attacks easier, so under heavy load closing connections early can be better.
- (Persistent connections) Default behaviour flipped between versions: HTTP/1.0 is non-persistent unless asked, HTTP/1.1 is persistent unless told otherwise.
- (HTTP pipelining) Sending several requests on one connection without waiting for each response. Not enabled in modern browsers because of broken intermediaries, complexity, and head-of-line blocking; only idempotent methods can be safely replayed. Replaced by HTTP/2 multiplexing.
- (Domain sharding) Browsers open around six parallel connections per host; some sites spread resources over several hostnames to get more. Page calls this obsolete under HTTP/2, where it can even hurt.

## Citable numbers & facts

| Fact | Location | Context note |
| --- | --- | --- |
| Browsers commonly open about 6 parallel connections per domain | Domain sharding | Historical default stated as "more common"; check against current browser behaviour |

## Relevant to concepts

- `connection-pooling`: why persistent connections exist (handshake cost, warm TCP) and the cost of holding idle ones.
- `dns-networking-basics`: connection reuse as the answer to repeated handshakes.
- `request-lifecycle`: how many TCP connections a page load needs.

## Warnings

- Covers HTTP/1.x only; modern clients mostly use HTTP/2 or HTTP/3 where one connection multiplexes requests.
- Says opening a connection is "resource-consuming" and slow without giving numbers; it does not mention TLS cost on top of TCP.
- The "Connection header ... usually retry-after" wording about making HTTP/1.0 connections persistent looks garbled on the page; do not rely on it (keep-alive is the usual value).
