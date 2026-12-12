---
source: aws-apigw-throttling
read_by: agent
date: 2026-12-12
sections_read: ["intro", "How throttling limit settings are applied", "Account-level throttling per Region", "Configuring API-level and stage-level throttling targets in a usage plan", "Configuring stage-level and method-level targets (skimmed)"]
---

# Notes: Throttle requests to your REST APIs (Amazon API Gateway developer guide)

> Notes are in English and in your own words. Whole page read from raw HTML converted to text (a short page). The page footer is rendered by script and was not present in the raw HTML, so no license text was seen.

## Key points

- (Intro) Throttles and quotas are best-effort targets, not hard ceilings. API Gateway uses the token bucket algorithm where one token pays for one request; a burst allows a planned overshoot of the steady rate, and other factors can still let limits be exceeded.
- (Intro) When requests exceed both the steady rate and the burst capacity, clients may get 429 Too Many Requests and are expected to retry in a rate-limited way.
- (How settings are applied) There are four layers: limits set by AWS for a whole Region, a per-account limit across all APIs in a Region (can be raised on request), per-API per-stage or per-method limits, and per-client limits tied to API keys in a usage plan. Per-API and per-stage limits cannot exceed the Region limits, and per-client limits cannot exceed the per-account limit.
- (How settings are applied) Precedence when a request arrives: per-client or per-method limits from a usage plan first, then per-method limits on the stage, then the account limit, then the Regional AWS limit.
- (Account-level) The rate is requests per second at steady state, and the burst is the bucket size, i.e. how many requests it will serve at once before returning 429.
- (Usage plan) The throttling rate is the speed at which tokens are added, the burst is the capacity of the bucket; plans identify callers by API key, which is how per-customer limits for an API provider are expressed.

## Citable numbers & facts

| Fact | Location | Context note |
| --- | --- | --- |
| Rate = token refill per second, burst = bucket capacity | Configuring API-level and stage-level throttling targets in a usage plan | Direct mapping of the two knobs to token bucket |
| Four limit layers: AWS Regional, account, API/stage/method, per client | How throttling limit settings are applied | Numeric defaults live on the separate quotas page, not read |

## Relevant to concepts

- `rate-limiting`: shows a managed gateway exposing token bucket as two settings (rate, burst), layered limits, and per-API-key client limits.
- `load-balancer-reverse-proxy`: throttling as a responsibility of the gateway or proxy tier in front of the application.

## Warnings

- Vendor docs for one product (REST APIs in API Gateway); HTTP and WebSocket APIs have their own pages not read.
- Explains configuration, not how the algorithm works internally; pair with a source on algorithms.
- No date and no author on the page; no license text seen (script-rendered footer). The awsdocs/amazon-api-gateway-developer-guide repo has a CC-BY-SA-4.0 LICENSE but its README says it is archived and no longer updated (checked by the reviewer), so it does not license the live page; all-rights-reserved stands.
