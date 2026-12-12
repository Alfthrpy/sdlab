---
source: tene-how-not-to-measure-latency
read_by: agent
date: 2026-12-12
sections_read: ["InfoQ page: summary, bio, metadata", "All 73 slides of the deck (viewed as images, in order)", "Video (54:23): NOT watched, no transcript on the page"]
---

# Notes: How NOT to Measure Latency (Gil Tene, QCon San Francisco 2015, InfoQ)

> Notes are in English and in your own words. Based only on the slide deck shown on the InfoQ page; the spoken explanation was not available, so where a slide is only a chart the note says what the chart shows, not what the speaker said. Slide numbers count from the title slide.

## Key points

- (Slides 5-7) Framing: latency is how long one operation took; every occurrence has its own latency; what matters is how latency behaves over time, not a single "common case". The opening example is a monitoring chart that plots percentile lines (up to the 95th) as a smooth strip and so hides a spike.
- (Slides 8-16) The author argues that tools avoid plotting the maximum because it would dominate the scale, yet the maximum is what hides; a real dashboard example looks fine until the 99th percentile line is added, which sits an order of magnitude higher. He also points out that an average over per-minute percentile values is meaningless: with one bad minute among a run of small values the "average of maxima" gives a number that nothing in the system ever experienced.
- (Slides 17 and 29) Percentiles cannot be averaged ("period", slide 17), and a long-window high percentile (such as a 99.999th percentile for an hour) cannot be rebuilt from short-interval 99th percentile reports (slide 29).
- (Slides 18-27) Is the 99th percentile rare? For a page with many requests, the share of page views that include at least one 99th-percentile response is high: a table of real sites with about 30 to 280 requests per page gives roughly 27 to 94 percent of page loads. The slides' worked example: a session of 5 page loads with 40 resources each (200 requests) means about 18 percent of users see at least one response worse than the 99.9th percentile, and the 95th-percentile user in such a session meets a response at about the 99.97th percentile of requests (slide 26). The tip (slide 27) is that the median response time is a number that almost all page views can be worse than.
- (Slides 28-36) Use histograms that keep high percentiles (HdrHistogram is named on slide 30). Real latency distributions are not normal: a slide shows a distribution with a mean of 0.06 ms and standard deviation 0.21 ms whose 99.999th percentile is about 184 standard deviations away, so mean and standard deviation say nothing about the tail.
- (Slides 37-45) Coordinated omission: a load generator that sends the next request only after the previous one completes, or timing code that measures only the operation itself, silently stops sampling exactly when the system stalls. The worked example: a system doing 100 requests/s at 1 ms is stalled for 100 s; naive measurement collects 10,000 fast results and one 100-second result, reporting about 10.9 ms average and a 99.99th percentile of 1 ms, while the true picture (about 10,000 results that should have been delayed) gives a median of 1 ms but a 75th percentile of about 50 s and a 99.99th percentile near 100 s. A "correction" that merely adds synthetic fill-in samples is also shown and criticized, and a system that is slower but never stalls can look worse than one that stalls.
- (Slides 46-48) Response time (including queueing, like waiting in a coffee-shop line) versus service time (the barista's work). Coordinated omission usually makes a number you think is response time represent only service time.
- (Slides 49-58) Charts at 2K, 20K, 60K, 80K and 90K ops/s compare service time and response time curves: at low rates the two curves coincide, as the rate approaches saturation they diverge sharply, and at the highest rate response time is orders of magnitude above service time (thousands of ms versus tens of ms). A tweet-style slide jokes that blue is how we all benchmark and red is the truth.
- (Slides 59-73) Sustainable throughput is the rate at which service levels hold; compare systems by full percentile curves at several throughputs, not at their breaking point. An example compares two systems at the same and at different loads (e.g. one carries 4x or 10x the throughput for similar 99th/99.9th percentile), and shows a system with 200-1400 ms stalls versus one with a flat line. The closing slide asks what your load would look like on each system.

## Citable numbers & facts

| Fact | Location | Context note |
| --- | --- | --- |
| 5 page loads x 40 resources: about 18% of users see at least one response beyond the 99.9th percentile | slides 25-26 | Arithmetic on stated assumption, independent requests |
| 100 req/s system stalled for 100 s: naive average 10.9 ms vs real 99.99th percentile about 100 s | slides 40-42 | Illustration of coordinated omission |
| Mean 0.06 ms, std dev 0.21 ms, 99.999th percentile about 184 sigma from the mean | slide 36 (slide 35 is the plain chart) | Example from the author's data |

## Relevant to concepts

- `percentiles-tail-latency`: why averages and averaged percentiles mislead, why high percentiles matter for pages with many requests.
- `load-testing` or `capacity-headroom` (labs): coordinated omission in load generators, and the idea of reading latency at a known sustainable throughput rather than at the breaking point.

## Warnings

- Slides only: no transcript, video not watched; check any claim attributed to "the speaker" against the video first.
- Some probability figures assume independent requests; real requests on a page are correlated, so present them as order-of-magnitude illustrations.
- Java/GC-centered context (the speaker's company sells a JVM), though the measurement points are general.
- No license for the talk; all rights reserved, rewrite only.
