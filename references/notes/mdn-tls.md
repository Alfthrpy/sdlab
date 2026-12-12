---
source: mdn-tls
read_by: agent
date: 2026-12-12
sections_read: ["intro", "TLS handshake", "Configuring TLS", "Server authentication", "Mixed content (skimmed)", "Upgrading HTTP connections"]
---

# Notes: Transport Layer Security (TLS) (MDN)

> Notes are in English and in your own words. Whole page read from raw HTML converted to text. The page URL redirected from /Web/Security/Transport_Layer_Security to /Web/Security/Defenses/Transport_Layer_Security.

## Key points

- (intro) TLS lets a client talk to a server over an untrusted network and gives three properties: encryption, tamper detection (integrity), and authentication, which on the web usually means the server proves its identity to the client. HTTP over TLS is HTTPS, the defence against a machine-in-the-middle.
- (TLS handshake) The handshake happens when a connection starts and settles five things: the TLS version (1.3, RFC 8446, is current; 1.2 is still seen; 1.0 and 1.1 should not be used), the cipher suite, optional client authentication (rare on the web), server authentication, and a shared secret key. After that, everything including HTTP headers and bodies is encrypted with that key.
- (Server authentication) A server needs a digital certificate that binds its public key to its domain name; Let's Encrypt is a free certificate authority, and many hosts manage certificates automatically.
- (Upgrading HTTP connections) Redirecting http to https with a 301 leaves the first request open to interception (SSL stripping). The Strict-Transport-Security header makes browsers go straight to https on later visits; the browser preload list covers the very first visit.
- (Configuring TLS) Points to Mozilla's recommended server configurations and a generator rather than describing choices.

## Citable numbers & facts

| Fact | Location | Context note |
| --- | --- | --- |
| TLS 1.3 is current and the most widely used; 1.0 and 1.1 should no longer be used | TLS handshake | Page date Feb 2026 |

## Relevant to concepts

- `dns-networking-basics`: beginner-level answer to "what happens in the TLS handshake and why it is needed".
- `request-lifecycle`: where TLS sits after TCP and before the first HTTP bytes.
- `load-balancer-reverse-proxy`: TLS termination is a proxy job (the page only implies this by mentioning hosts that manage certificates).

## Warnings

- Lists what the handshake agrees on but not the message exchange, how many network round trips it adds, or session resumption; use rfc-9846-tls13 section 2 for that.
- Web-security oriented: aimed at site owners, not at backend latency analysis.
