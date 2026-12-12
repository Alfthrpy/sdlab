---
source: dapper-2010
read_by: agent
date: 2026-12-12
sections_read: ["Abstract", "1 Introduction and 1.1", "2 Distributed Tracing in Dapper (2.1-2.6)", "3 Deployment Status (3.1-3.3)", "4 Managing Tracing Overhead (4.1-4.6)", "5 General-Purpose Dapper Tools (5.1, 5.2)", "6 Experiences (6.1-6.6)", "7 Other Lessons Learned", "8 Related Work (skimmed)", "9 Conclusions"]
---

# Notes: Dapper, a Large-Scale Distributed Systems Tracing Infrastructure (Google technical report, April 2010)

> Notes are in English and in your own words. Read in full on 2026-12-12 through raw text extraction (pdftotext) of the 14-page PDF linked from the Google Research publication page (research.google.com/archive/papers/dapper-2010-1.pdf). Figures and the Figure 6 UI walkthrough were seen only as captions. Section numbers follow the extracted text; the extraction placed some headings away from their bodies, so numbering of the later sections (7 to 9) is inferred from order. The PDF's first page says "Google Technical Report dapper-2010-1, April 2010", so this is a technical report, not a conference paper.

## Key points

- (1) Motivation: a request may touch hundreds or thousands of machines across services built by different teams, so an engineer who sees only end-to-end latency cannot tell which service is slow. Two requirements follow: tracing must be deployed everywhere (gaps make the data misleading) and must be always on (odd behavior is hard to reproduce). Design goals: low overhead, no need for application developers to do anything (transparency), scalability, and trace data available soon after generation (target about a minute).
- (2) Two families of approaches: black-box (infer relationships statistically from message records, no instrumentation but needs more data and is less precise) and annotation-based (tag every record with a global id that follows the request). Dapper is annotation-based, but puts the instrumentation inside a few shared libraries so applications need not change.
- (2.1) Data model: a trace is a tree of spans. A span is a unit of work (typically one RPC) with a name, a span id, a parent id, and timestamped records for start and end and optional annotations. A root span has no parent. All spans of one trace share a trace id; ids are 64-bit and probabilistically unique. An RPC span usually contains events from both client and server, so clock skew between hosts matters; the analysis uses the fact that a request is sent before it is received to bound the server-side timestamps.
- (2.2) How context follows the request: a trace context (trace id, span id) is stored in thread-local storage while a thread handles a traced path; callbacks created through the common control-flow library capture their creator's context, so it follows asynchronous work; the RPC library sends the ids from client to server. Non-RPC protocols and unusual control-flow primitives need manual propagation.
- (2.3) Applications can add their own annotations (text or key-value) through a small API, with a cap per span so they cannot crowd out the structural data.
- (2.4, 4.1-4.5) Sampling is what makes it cheap enough. The first production version sampled uniformly 1 in 1024 requests, which worked for high-traffic services because anything important shows up thousands of times. Low-traffic services need higher rates, so the team was moving to adaptive sampling that targets a rate of traces per unit time and records the actual probability used with each trace. Measured per-operation costs are tens to hundreds of nanoseconds; the effect on a web-search workload was visible in latency at high sampling rates (16% average latency increase when every request was traced) and disappeared into noise at 1/16 or lower.
- (2.5, 5, 4.6) Collection is out-of-band: spans are written to local logs, pulled by a daemon, and stored in a central Bigtable repository, with one trace per row. Median collection delay under 15 seconds; the 98th percentile sometimes grows to hours. Out-of-band was chosen because sending trace data in response headers would be large relative to responses (often under 10 KB) and because not all calls are perfectly nested. A second sampling step in the collection pipeline hashes the trace id so whole traces are kept or dropped, controlling storage and write rate; more than 1 TB of sampled trace data per day at the time.
- (2.6) Payloads are not logged for privacy and security; developers can opt in through annotations. Traces were also used to check that sensitive services only talk to allowed components.
- (3) Coverage: the instrumentation is under 1,000 lines of C++ and under 800 of Java; nearly all production processes support tracing; roughly 70 applications (40 C++ and 33 Java) needed manual propagation; tracing can be switched off per service, and it was off by default early on until confidence grew.
- (5, 5.1) Access: by trace id, in bulk through MapReduce, and through one index (service name, host, timestamp). A web UI shows summaries of execution patterns, latency histograms, and a timeline view for single traces; roughly 200 engineers use it on a normal weekday.
- (6) Experiences: use during development (Ads Review team found needless serial calls, reads sent to the expensive master instead of replicas, and reported two orders of magnitude latency improvement); tracing linked to exception reports through trace ids; inferring service dependencies; finding long-tail latency in universal search (problems on the critical path, such as transient network slowness); attributing shared-storage load to the users causing it.
- (6.5) Limits during incidents: example traces are enough for a catastrophic failure, but aggregate analysis was too slow (not within 10 minutes) to help much with fast-moving problems in shared storage.
- (7) Limitations listed by the authors: batching or coalescing means one traced request is blamed for work done for many; batch jobs need a different unit than a user request; knowing which part is slow is not the same as knowing the root cause (for example a request slowed by others queued before it); kernel-level events are hard to tie to a trace.

## Citable numbers & facts

| Fact | Location | Context note |
| --- | --- | --- |
| First production sampling rate: 1 in 1024 requests | 4.4 | Uniform rate; adaptive sampling was being deployed |
| Tracing every request raised web-search average latency by 16.3% and cut throughput by 1.48%; at 1/16 sampling the changes were 2.12% and 0.08%; at 1/1024, -0.20% and -0.06% | 4.3, Table 2 | Experimental error given as 2.5% (latency) and 0.15% (throughput); non-adaptive sampling |
| Root span creation about 204 ns, non-root about 176 ns | 4.1 | On a 2.2 GHz x86 server |
| Dapper daemon never above 0.3% of one core; spans average 426 bytes; under 0.01% of network traffic | 4.2 | Worst-case load test |
| Median collection latency under 15 s | 2.5 | 98th percentile can reach hours |
| More than 1 TB of sampled trace data per day | 4.6 | 2010 figure |
| Core instrumentation under 1,000 lines C++ and under 800 lines Java | 3.1 | Plus about 500 lines for key-value annotations |

## Relevant to concepts

- `distributed-tracing`, `trace-context-propagation`: trace id, span id, parent id, context following the request across threads and RPCs.
- `trace-sampling`: why sample, uniform versus adaptive, head sampling versus the collection-stage sampling that keeps whole traces.
- `observability-three-pillars`: tracing as the way to find which service in a chain is slow; the SRE book chapter on troubleshooting (`sre-book-effective-troubleshooting-ch12`) uses Dapper in a case study.
- `tail-latency`: universal-search long-tail case study (6.3), relevant next to `tail-at-scale-cacm13`.

## Warnings

- 2010, Google-internal, one RPC framework and homogeneous stack; open-source tracing today (OpenTelemetry and similar) differs in format and propagation (the W3C trace-context header is not in the paper). Treat the paper as the origin of the model, not a how-to.
- Numbers are from Google's 2010 fleet; do not present them as typical.
- No license text in the PDF or on the publication page; rewrite only.
