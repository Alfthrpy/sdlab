---
source: sdp-pastebin-usage-estimate
read_by: agent
date: 2026-12-12
sections_read: ["Step 1: use cases, constraints and assumptions, 'Calculate usage' (read in full)", "Steps 2 and later (skimmed for traffic numbers only)", "Twitter, query-cache, web-crawler, mint, social-graph, sales-rank solutions (the 'Calculate usage' parts skimmed for the conversion table)"]
---

# Notes: Design Pastebin.com (System Design Primer solution)

> Notes are in English and in your own words. Read as raw markdown. The page is a design exercise written for interviews, so every input number is an assumption chosen by the author, not a measurement.

## Key points

- (Step 1, "State assumptions") The estimate starts from a handful of stated inputs: number of users, writes per month, reads per month, and a read-to-write ratio. Here that is 10 million users, 10 million new pastes and 100 million reads per month, a 10:1 ratio.
- (Step 1, "Calculate usage", size per item) Storage per item is built bottom-up by adding the fields of one record (a short link, an expiry value, a timestamp, a path) to the content size, which gives a total slightly above the content alone (about 1.27 KB for 1 KB of text).
- (Step 1, storage) Monthly new storage is items per month times size per item; the multi-year figure just multiplies by the number of months (about 12.7 GB per month and about 450 GB over three years here). The author also counts how many short links exist after three years (360 million), which tells you the key space needed.
- (Step 1, QPS) Requests per second come from dividing monthly volume by the number of seconds in a month. The page uses a round 2.5 million seconds per month, and gives a conversion ladder: 1 request/s is about 2.5 million per month, 40/s is about 100 million, 400/s is about 1 billion. With that ladder, 10 million writes is about 4 per second and 100 million reads is about 40 per second.
- (Step 3, caching discussion) The author labels the 40 reads/s an average and says peak is higher and traffic is uneven; the assumptions list also says traffic is not evenly distributed, but no peak multiplier is given anywhere.
- (Other solutions, skimmed) The same conversion ladder is reused in each solution; the Twitter page scales the inputs up to about 500 million items per day, which gives numbers (about 100 thousand reads/s) that clearly exceed one machine, so the same method gives both a "fits on one box" and a "does not fit" answer depending on inputs.

## Citable numbers & facts

| Fact | Location | Context note |
| --- | --- | --- |
| About 2.5 million seconds in a month | Step 1, conversion guide | Rounding of 30 days times 86,400 s; fine for estimation |
| 1 req/s is about 2.5 million requests per month | Step 1, conversion guide | The reverse conversion, 40 req/s is 100 million per month |
| Example inputs: 10M writes and 100M reads per month, 1 KB content | Step 1 | Assumptions of the exercise |
| Results: about 4 writes/s and 40 reads/s average; about 12.7 GB new data per month | Step 1 | Derived by the author from the inputs |

## Relevant to concepts

- `back-of-envelope-estimation`: a complete worked chain from users and monthly volume to storage and average QPS; the conversion table is a good mental-math anchor. It supports the "estimate QPS and storage" part of the objective.

## Warnings

- Teaches only average QPS and storage. It does not teach a peak multiplier, and it does not compute bandwidth (QPS times response size); a lesson must derive those itself, label the multiplier as an assumption, and cite another source or none.
- The inputs are interview-style assumptions, so a lesson should show how to replace them with the learner's own measured numbers.
- It does not compare the result with one machine's measured capacity; the "compare with one machine" objective needs a separate source (see capacity notes).
- CC BY 4.0 (LICENSE.txt in the repo); adaptation needs the attribution line in the registry entry.
