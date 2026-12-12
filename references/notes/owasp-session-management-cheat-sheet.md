---
source: owasp-session-management-cheat-sheet
read_by: agent
date: 2026-12-12
sections_read: ["Introduction", "Session ID Properties", "Session Management Implementation (incl. Server-Side Session Token Storage)", "Transport Layer Security", "Cookies", "Session ID Life Cycle", "Session Expiration", "Manual Session Expiration", "HTML5 Web Storage, Web Workers, additional client-side defenses, attack detection, WAF: skimmed"]
---

# Notes: Session Management Cheat Sheet (OWASP Cheat Sheet Series)

> Notes are in English and in your own words. Read as raw HTML converted to text. This is a security reference; it does not compare scaling options.

## Key points

- (Introduction) HTTP itself is stateless, so a session is built by giving the client an identifier that the server maps back to authentication and access state. Once a user is authenticated, the session ID is as powerful as the credentials used to log in, so stealing it means impersonation.
- (Session ID Properties, content) The ID should be an opaque random value with no meaning; the data and the meaning belong on the server in a session store. Entropy of at least 64 bits is required by the sheet, and for self-made IDs it recommends a cryptographic random generator with at least 128 bits. Prefer the framework's built-in session management over homemade code.
- (Implementation, server-side storage) The store must be protected: anyone who can read stored raw tokens can reuse them. The sheet describes storing only a hash of the secret part, restricting access to the store and encrypting backups and replicas.
- (Implementation, exchange) Cookies are the preferred carrier; accept only cookies, not URL parameters, which leak through logs, history and Referer headers and help session fixation.
- (Cookies) The Secure, HttpOnly and SameSite attributes are expected on session cookies, with narrow Domain and Path, and name prefixes such as the host prefix recommended for session IDs. Use HTTPS for the whole session.
- (Life Cycle) Renew the ID after any privilege change, most importantly at login, to block session fixation; never accept an ID the server did not generate.
- (Expiration) Every session needs an idle timeout and an absolute timeout, both enforced on the server because client-side timers can be manipulated. For idle timeouts it gives example bands (a few minutes when the application is high-value, up to about half an hour when low-risk) and stresses they are illustrations, not caps.
- (Manual expiration) Logout must kill the session at the server; wiping the cookie in the browser alone leaves any stolen copy usable. Every ID that belongs to the same logical session must be revoked at once.
- (Consequence for scaling, my reading) A design whose server holds no per-user state and whose client holds all session data cannot revoke a session or enforce a server-side timeout without extra machinery; the sheet's requirements assume a server-side record exists.

## Citable numbers & facts

| Fact | Location | Context note |
| --- | --- | --- |
| Minimum entropy of 64 bits for IDs; 128 bits if you generate IDs yourself | Session ID Entropy, Session ID Content | Sheet's requirement |
| Idle timeout example bands: 2 to 5 min for high value, 15 to 30 min for low risk | Session Expiration | Examples, not limits |

## Relevant to concepts

- `stateless-services-sessions`: the risk side of the comparison, namely revocation, expiry and theft. Supports statements such as "a signed cookie cannot be revoked at logout without a server-side list" (together with django-docs-sessions) and why a shared session store must be protected like a credential database.

## Warnings

- CC BY-SA 4.0: an adaptation must be released under the same license (ShareAlike).
- No scaling comparison and no discussion of load balancers; sticky sessions appear only in passing in the WAF section.
- The sheet also covers JWT/localStorage advice and WAF measures that are outside the course scope.
