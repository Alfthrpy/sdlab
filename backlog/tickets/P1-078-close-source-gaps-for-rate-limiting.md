---
id: P1-078
title: "Close source gaps for rate limiting, DNS/TCP/TLS, and distributed transactions"
milestone: M1
type: research
owner: agent
review: agent
status: done
priority: medium
depends_on: []
estimate: 1
outputs: []
---

## Context

Found in P1-023 (concept-to-source mapping). Three concepts have fewer than two sources that genuinely cover them, so they were mapped with the closest approved sources and are still thin:

- `rate-limiting` (Unit 2): only `sre-book-handling-overload-ch21` (per-customer limits) and `aws-builders-load-shedding`; no source explains rate-limiter algorithms (token bucket, sliding window) or per-client limits for API providers.
- `dns-networking-basics` (Unit 2): DNS is covered by `sre-book-load-balancing-frontend-ch19` and `system-design-primer`; `mdn-http-overview` covers TCP round trips and persistent connections only at sentence level, mentions TLS in passing, and has nothing on DNS; no registered source explains the TCP or TLS handshake (its registry note overstates the exclusion and should be reworded when sources are re-verified).
- `distributed-transactions` (Unit 5): no registered source covers saga or two-phase commit. It is mapped to `spanner-osdi12` (abstract page only was read) and `microservices-io-transactional-outbox` (related, but not about sagas).

## Tasks

1. Rate limiting: find one or two free sources on rate-limiter algorithms and per-client limits (vendor-neutral or an operator's engineering post).
2. DNS/TCP/TLS: find one free, beginner-level source each for the TCP handshake and connection reuse, and for the TLS handshake (RFC, MDN, or an operator guide).
3. Distributed transactions: find free sources for saga and for two-phase commit (original saga paper, a pattern catalogue, or a database docs page); read `spanner-osdi12` beyond the abstract page if it stays in the mapping.
4. Register new sources as `candidate` with `verified_on`; note anything not found as a gap. Do not edit `curriculum/concepts.yaml`; the owner of P1-023 follow-up (or a later ticket) updates the mapping once the sources are approved.

## Done criteria

- [x] Every task above is done or recorded as a gap with a proposed action
- [x] `python scripts/validate.py` passes

## Notes

Fourteen new `candidate` entries in `references/registry.yaml` plus a corrected note on `mdn-http-overview`, all opened on 2026-12-12 as raw text and reopened by `source-verifier` (first verdict: FAIL, one blocking fix; all fixes applied). Reading notes are in `references/notes/`. `spanner-osdi12` was re-read in P1-076 and not redone.

| Gap | Result | Entries |
| --- | --- | --- |
| Rate-limiter algorithms | **Closed.** Cloudflare compares fixed window, per-request timestamps, leaky bucket and the sliding-window approximation with a worked example (its choice is partly forced by memcached limits); Stripe and AWS API Gateway cover token bucket. | `cloudflare-blog-rate-limiting-2017`, `stripe-blog-rate-limiters`, `aws-apigw-throttling` (all T2, all-rights-reserved) |
| Per-client limits | **Closed.** Stripe's per-user limiter plus concurrent-request limiter and load shedders; API Gateway usage plans and API keys. | same three |
| TCP handshake and connection reuse | **Closed at HTTP/1.x level.** MDN pages are thin and give no round-trip cost; RFC 9293 gives the authoritative handshake and TIME-WAIT. HTTP/2 multiplexing and client-side connection pooling are not covered beyond a mention. | `mdn-tcp-handshake`, `mdn-http-connection-management` (T2, CC BY-SA 2.5), `rfc-9293-tcp` (T2) |
| TLS handshake | **Partly closed.** MDN lists what the handshake agrees on; the message flow, resumption and 0-RTT exist only in the RFC (a spec, not a tutorial). Remaining gap: no free beginner source shows the TLS message flow with its latency cost (1 vs 2 round trips). Proposed action: a small follow-up ticket for an operator or CDN learning-center explainer; until then the lesson derives round trips from the RFC figures. | `mdn-tls` (T2), `rfc-9846-tls13` (T2) |
| DNS (optional) | **Closed at a basic level.** Resolver chain and TTL caching; nothing on negative caching, propagation pitfalls or failure modes. Proposed action: **accept**. | `aws-route53-what-is-dns` (T2, product-site explainer, tier a judgment call) |
| Saga | **Closed.** Pattern mechanics and anomalies (Azure), short definition (microservices.io), original definition and compensating transactions (1987 report). | `azure-saga-pattern` (T2, CC-BY-4.0), `microservices-io-saga` (T2), `saga-garcia-molina-1987-tr` (T3) |
| Two-phase commit | **Closed.** Gray and Lamport sections 2 and 3 (message and write cost, blocking) and PostgreSQL's participant side. No plain-language beginner page exists in the set; the paper is formal. Optional follow-up: the Bernstein, Hadzilacos, Goodman textbook chapter (free PDFs on a Microsoft Research page, copyright not checked). | `gray-lamport-consensus-commit-2004` (T3), `pg-docs-prepare-transaction` (T2, PostgreSQL license) |

- Verifier fixes applied: **RFC 8446 was obsolete.** The RFC Editor page says it is obsoleted by RFC 9846 (July 2026, a minor backward-compatible update). I confirmed that, replaced the entry with `rfc-9846-tls13` (id renamed, nothing else referenced it), and re-read sections 1, 1.2, 1.3, 2, 2.2 and 2.3 there. Also fixed: a "double-sized burst" claim that the Cloudflare post does not make; the API Gateway layering sentence; an "idempotent consumer" link claimed on the microservices.io page; unsupported "safe only for idempotent requests" wording on 0-RTT (now marked as the course's own inference); `sections_read` front matter on three notes; the Azure saga license (see below).
- Licenses: `azure-saga-pattern` is now CC-BY-4.0 like the other Azure pattern entries. The basis is the README text of MicrosoftDocs/architecture-center, read by the verifier on a mirror because github.com was not reachable; reconfirm on github.com when possible. `aws-apigw-throttling` stays all-rights-reserved: the awsdocs repo for this guide is archived, so it does not license the live page.
- Versions: the saga report is the Princeton technical report; the peer-reviewed version is "Sagas", SIGMOD '87, DOI `10.1145/38713.38742`. The Gray and Lamport entry is the arXiv preprint; the journal version is ACM TODS 31(1), 2006, DOI `10.1145/1132863.1132867`. Both DOIs were confirmed on Crossref only; neither ACM page was opened and neither version was read, so `doi` stays as it was.
- Reading limits: RFC 9293 read in parts (3.4.1, 3.5, 3.6); RFC 9846 not read from section 3 onward; the saga report was read as scanned images up to report page 14 of 20.
- Not done: no entry is `approved`; `concepts.yaml` and `coverage.md` are unchanged (the ticket forbids the former). `verified_on` was set by the researcher; the verifier's reopening supports those dates.
- `validate.py`: 0 errors, 32 warnings (the new one is the missing DOI on the saga report).
