---
source: twelve-factor-app
read_by: agent
date: 2026-12-12
sections_read: ["VI. Processes (in full)", "VIII. Concurrency (in full)", "IX. Disposability (in full)", "Factor list page (earlier session)", "Backing services and Config pages: opened only, not read closely"]
---

# Notes: The Twelve-Factor App (Adam Wiggins, last updated 2017)

> Notes are in English and in your own words. Read as raw HTML converted to text. Only the factors that bear on stateless services, sessions and scaling out are summarized.

## Key points

- (VI Processes) The app should run as one or more stateless, share-nothing processes. Anything that must last goes to a backing service, typically a database.
- (VI Processes) Process memory and local disk may serve as a short, single-request scratch area (for example, download a file, process it, store the result in the database). No later request or job may depend on what an earlier one left in memory or on disk: with several processes the next request likely lands elsewhere, and even one lone process forgets its local state whenever it is restarted, redeployed or moved.
- (VI Processes) Compiling assets belongs to the build stage, not to a runtime filesystem cache.
- (VI Processes, sticky sessions) The page rejects the habit of holding a visitor's session in one process's memory and routing that visitor back to the same process; it says this breaks the method and must not be depended on. Its recommendation is to keep session data in a store that can expire entries by itself, with Memcached and Redis as the examples.
- (VIII Concurrency) Scale by running more processes, and different process types for different work (web processes, worker processes). A single machine or VM can only grow so far (vertical scaling), so the app must also be able to spread across several machines; this works smoothly because processes share nothing and can be added horizontally.
- (IX Disposability) Processes should start in seconds, stop gracefully on a termination signal (stop accepting new requests, let current ones finish), and survive sudden death; worker jobs must be safe to run again (transaction or idempotent), so a job returns to the queue when its worker disappears.

## Citable numbers & facts

| Fact | Location | Context note |
| --- | --- | --- |
| Sticky sessions are ruled out by the method | VI Processes | Opinionated rule, stated without measurements |
| Session state belongs in an expiring datastore (Memcached, Redis) | VI Processes | Suggestion, not a comparison |
| Page last updated 2017 | footer | Method from the Heroku era |

## Relevant to concepts

- `stateless-services-sessions`: the shortest statement of the rule (no state that the next request needs inside the process) and the explicit position on sticky sessions; pair with django-docs-sessions (storage options) and aws-alb-sticky-sessions (how stickiness works).
- `simple-deploys` (restart wipes local state, graceful shutdown) and `load-balancer-reverse-proxy`.

## Warnings

- Argument by assertion: the Processes page names the rule and one reason, but does not compare signed cookies, shared stores and sticky sessions or discuss their costs (extra network hop, store as a new dependency, cookie size).
- Written for PaaS-style apps; some factors (config via environment, log streams) need translating to a plain VPS.
- License conflict (site footer all rights reserved versus MIT in the repository LICENSE); see the registry notes. Rewrite only.
