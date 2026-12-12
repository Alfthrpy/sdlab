---
source: sre-workbook-alerting-on-slos-ch5
read_by: agent
date: 2026-12-12
sections_read: ["Alerting Considerations", "Ways to Alert on Significant Events (approaches 1 to 6)", "Low-Traffic Services and Error Budget Alerting", "Extreme Availability Goals", "Alerting at Scale", "Conclusion"]
---

# Notes: The Site Reliability Workbook, Chapter 5: Alerting on SLOs

> Notes are in English and in your own words. Read in full on 2026-12-12 as raw HTML fetched with curl and converted to text (the whole chapter, about 30,000 characters; the Prometheus rule snippets were read, the figures only as captions). It assumes the reader already knows SLI, SLO and error budget (see `sre-book-slo-ch4` and `sre-workbook-implementing-slos`). Its examples use a request-based service with a 99.9% SLO over 30 days and Prometheus syntax, but the authors say the approach applies in any alerting system. The progression through six increasingly good alert rules is what makes it usable for beginners.

## Key points

- (Alerting Considerations) The goal is to be notified about a significant event, meaning one that consumes a meaningful share of the error budget. Four properties judge an alert rule: precision (share of alerts that were significant), recall (share of significant events that alerted), detection time, and reset time (how long the alert keeps firing after the problem is fixed).
- (1, error rate over a short window above the SLO threshold) Detects a total outage in under a second of budget time and has good recall, but low precision: a 0.1% error rate for 10 minutes would page while using only about 0.02% of the monthly budget; in the extreme one could get up to 144 alerts a day and still meet the SLO.
- (2, longer window) Choosing a window that matches "5% of budget" (36 hours) fixes precision but gives a very poor reset time (an outage alerts after about 2 minutes and then keeps firing for 36 hours) and is expensive to compute.
- (3, a "for" duration on the alert) Not recommended: the wait does not scale with severity (a 100% outage waits as long as a 0.2% error rate), and a signal that flickers around the threshold resets the timer so it may never fire. Example in the chapter: repeated 5-minute 100% error spikes every 10 minutes never alert although they use 35% of the budget.
- (4, burn rate) Burn rate is how fast the service uses budget relative to what the SLO allows: 1 means the budget runs out exactly at the end of the window; 2 means in half the time. Table 5-4 (99.9% SLO, 30-day window): burn rate 1 is 0.1% errors and 30 days, 2 is 15 days, 10 is 3 days, 1000 (everything failing) is about 43 minutes. To page when 5% of the budget is spent in one hour, alert on burn rate 36 over a 1-hour window. Limitation: a burn rate of 35 never alerts although it exhausts the budget in about 20.5 hours; reset time is still 58 minutes.
- (5, multiple burn rates) Several rules with different windows so slow burns are not missed. Suggested starting points: page when 2% of the budget goes in 1 hour (burn rate 14.4) or 5% in 6 hours (burn rate 6); open a ticket (no page) when 10% goes in 3 days (burn rate 1). Pages are for things that need a human now; slow burns get a ticket. Downside: more numbers, longer reset time, and the need to suppress duplicate notifications for one incident.
- (6, multiwindow multi-burn-rate) Add a second, shorter window to each rule and require both to be over the threshold; the short window is about one twelfth of the long one. This keeps the speed of the long window but stops the alert soon after the errors stop (for example 1 hour AND 5 minutes at burn rate 14.4 resets in about 5 minutes instead of an hour). Table 5-8 recommended setup for a 99.9% SLO: page at 14.4x with 1 h and 5 min windows (2% of budget); page at 6x with 6 h and 30 min (5%); ticket at 1x with 3 days and 6 hours (10%). The authors conclude this is usually the best approach.
- (Low-Traffic Services) With little traffic one failed request can look like a huge burn rate (the chapter's example: 10 requests an hour, one failure is a 1,000x burn and 13.9% of the monthly budget). Options: generate synthetic traffic (with the caveat that it can hide real user failures), combine related small services into one group for alerting, make failures cheaper (client retries with backoff and jitter, fallbacks), or lower the SLO or lengthen the window if a single failure does not really matter to users.
- (Extreme Availability Goals) A 90% SLO could never fire the 2%-in-1-hour page rule because a full outage burns only 1.4% in an hour; a 99.999% monthly target would be exhausted in about 26 seconds by a full outage, shorter than many metric collection intervals, so alerting cannot defend it and the design must make a total outage unlikely (for example rolling a change out to 1% of users first, which buys about 43 minutes; the chapter points to canarying).
- (Alerting at Scale) Do not tune alert parameters per service; pick one set and apply it everywhere. For many request types, group them into a few classes with shared targets (the chapter's example classes: CRITICAL 99.99%, HIGH_FAST 99.9%, HIGH_SLOW 99.9%, LOW 99%, NO_SLO).

## Citable numbers & facts

| Fact | Location | Context note |
| --- | --- | --- |
| Burn rate 1 = budget gone exactly at the end of the window; 99.9% SLO, 30 days: burn 2 = 15 days, 10 = 3 days, 1000 = 43 minutes | Approach 4, Table 5-4 | The 43 minutes is a total outage at a 99.9% SLO |
| 5% of a 30-day budget in 1 hour needs burn rate 36 | Approach 4 | Rule used for the single-burn-rate alert |
| Recommended page thresholds: 2% budget in 1 hour (burn 14.4), 5% in 6 hours (burn 6); ticket: 10% in 3 days (burn 1) | Approach 5, Table 5-6 | "Reasonable starting numbers", to be tuned to the service |
| Short window about 1/12 of the long window; 99.9% SLO setup: 1 h/5 min, 6 h/30 min, 3 days/6 h | Approach 6, Table 5-8 | Both windows must exceed the threshold |
| Full outage on a 99.999% monthly target exhausts the budget in about 26 seconds | Extreme Availability Goals | Why very high targets need design, not alerts |

## Relevant to concepts

- `slo-based-alerting`, `burn-rate-alerts`: the six-step story (why naive threshold alerts are noisy or slow) and the final multiwindow design are directly teachable, with the 99.9% numbers as the worked example.
- `alert-fatigue`, `paging-vs-ticketing`: precision/recall and the page-versus-ticket split.
- `error-budget`: burn rate as a way to talk about budget speed.
- `canary-releases`: the chapter ends by pointing to canarying as the protection when alerts are too slow.

## Warnings

- Written at Google scale for engineers who already run an on-call rota. For learners use one service with a 99.9% SLO and keep to approaches 1, 4 and 6; the chapter's own claim that approaches 1 to 3 are not viable is its judgment.
- The numbers are suggestions that "depend on the service", not rules. All percentages assume a 30-day window and a request-based SLI; the chapter says other windows need recomputing.
- License CC BY-NC-ND 4.0: no derivatives. Do not copy the tables or the Prometheus snippets; rewrite, and use original diagrams and examples.
