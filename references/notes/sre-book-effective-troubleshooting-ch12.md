---
source: sre-book-effective-troubleshooting-ch12
read_by: agent
date: 2026-12-12
sections_read: ["Examine (metrics, logging, exposing state, tracing mention)", "Case Study (App Engine latency)", "Making Troubleshooting Easier", "Conclusion"]
---

# Notes: Site Reliability Engineering, Chapter 12: Effective Troubleshooting

> Notes are in English and in your own words. Fetched as raw HTML with curl on 2026-12-12 and converted to text. The "Examine", "Case Study", "Making Troubleshooting Easier" and "Conclusion" sections were read in full; the first part of the chapter (the hypothetico-deductive troubleshooting loop, Triage, Test and Treat, Shakespeare debugging example) was skimmed only. The SRE book has no dedicated tracing chapter; this is the one place in the book where distributed tracing appears in practice.

## Key points

- (Examine) Metrics are the first stop; logs are the second; a third trick is to expose current state through endpoints (for example recent RPCs sent and received with their latency and error histograms). Tracing requests through the whole stack with a tool like Dapper is described as very powerful, with the caveat that different use cases lead to different tracing designs.
- (Logging) Text logs help real-time debugging, structured binary logs help later analysis; verbosity should be adjustable at run time, and sampling (the example is one in every 1,000 operations) keeps volume down when traffic is high.
- (Case Study) An internal customer saw latency, CPU and process count rise sharply with no code change and no traffic increase. The SRE team used Dapper to follow individual HTTP requests from the frontend proxy to the application's response and look at the RPCs each server made. That disproved the first theory (missing datastore index) because static-content requests were slow too, and showed about 250 ms of time spent in the app before its first RPC. Dapper could not explain that gap because it only traces RPC calls and no call occurred in that interval. The root cause was a bug that created thousands of extra objects checked on every request, found only after the developers added their own instrumentation.
- (Case Study lesson) A trace tells where time goes between RPCs, not why time passes inside one process; in-process time needs profiling or custom instrumentation. A mitigation (more CPU) bought time for a launch before the cause was found.
- (Making Troubleshooting Easier) Build observability (white-box metrics and structured logs) into each component from the start, give components well-understood interfaces, and carry a unique request identifier through all RPCs so log entries across services can be matched, which shortens diagnosis.

## Citable numbers & facts

| Fact | Location | Context note |
| --- | --- | --- |
| Example log sampling of one in every 1,000 operations | Examine, Logging | Given as an example, not a recommendation |
| About 250 ms in app code before its first RPC, invisible to Dapper | Case Study | Specific to that incident |

## Relevant to concepts

- `distributed-tracing`: a worked case of tracing narrowing a latency problem, and a clear statement of what spans cannot show (non-RPC time). Pairs with `dapper-2010`.
- `request-id-correlation`: the closing advice on a unique request id across services is the smallest useful step before full tracing.
- `troubleshooting-method`: metrics, then logs, then state endpoints, then traces.

## Warnings

- Tracing gets a few sentences and one case study, not a tutorial. Do not use this chapter as the main source for how spans, context propagation or sampling work; use `dapper-2010`.
- Google-internal tools (Dapper, Borgmon) are referenced; learners cannot use them.
- License CC BY-NC-ND 4.0: no derivatives. Rewrite only, and keep quotes minimal.
