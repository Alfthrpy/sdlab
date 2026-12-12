---
source: django-docs-sessions
read_by: agent
date: 2026-12-12
sections_read: ["Introduction", "Enabling sessions", "Configuring the session engine (database, cached, file, cookie-based)", "Session serialization", "API reference and settings: skimmed"]
---

# Notes: Django 6.1 Documentation, How to use sessions

> Notes are in English and in your own words. Read as raw HTML converted to text (page canonical version 6.1 on 2026-12-12). Django-specific names are given only where needed.

## Key points

- (Intro) A session framework keeps per-visitor data on the server and hides cookie handling; the cookie normally holds only a session ID, not the data. The exception is the cookie-based backend, where the data itself goes into the cookie.
- (Configuring the engine) Default storage is a database table. Convenient, but the page says it can be faster to keep sessions in a cache or in files.
- (Database-backed) One table stores all session data. (Inference, not stated on the page: it survives a restart, at the cost of a query per request that uses the session.)
- (Cached sessions) Needs a real shared cache such as Memcached or Redis; the page warns that a per-process in-memory cache is not suitable because it is not shared between processes. Two modes: cache only (fast, but evictions or a cache restart lose sessions and log users out) and a write-through mode that writes to both the database and the cache and falls back to the database on a cache miss. The page recommends the write-through mode unless the cache is persistent enough.
- (File-based) Sessions are files in a directory; this only works for one machine (or a shared file system), which the page does not state but follows from the path setting; my inference.
- (Cookie-based) Session data is signed with the secret key and stored in the cookie. Warnings listed: the data is signed, not encrypted, so the client can read it; the signature proves authenticity and integrity but not freshness, so an old cookie can be replayed; there is no server-side record, so logout does not invalidate a stolen cookie until the cookie's own age runs out; the common 4096-byte limit per cookie can be exceeded; a large cookie slows every request.
- (Serialization) Use JSON rather than pickle for session data, especially with the cookie backend: if the signing key ever leaks, an object format that executes code on load would turn the leak into remote code execution.

## Citable numbers & facts

| Fact | Location | Context note |
| --- | --- | --- |
| Cookie size limit commonly 4096 bytes | Using cookie-based sessions | Browser-dependent; the page says "common limit" |
| Default session storage is the database | Configuring the session engine | Django 6.1 default |
| Cookie sessions are not invalidated at logout | Using cookie-based sessions | Stateless signed token trade-off |

## Relevant to concepts

- `stateless-services-sessions`: the clearest source for comparing signed-cookie sessions (no server state, size limit, no revocation, replay) with a shared store (database or cache, centralized, eviction risk). Shows which choice lets any instance serve any request: cookie and shared store do, in-process memory and local files do not.

## Warnings

- Framework docs for one framework; session IDs, cookie attributes and rotation are only touched.
- Sticky sessions and load balancers are not mentioned; combine with aws-alb-sticky-sessions and twelve-factor-app (Processes).
- No license stated on the page; rewrite only.
