---
source: craver-stack-overflow-architecture-2016
read_by: agent
date: 2026-12-12
sections_read: ["Whole post: daily statistics, hardware list, layout, Ground Rules, The Internets, Load Balancers, Web Tier, Service Tier, Cache and Pub/Sub, Websockets, Search, Databases, Libraries"]
---

# Notes: Stack Overflow: The Architecture, 2016 Edition (Nick Craver, 2016-02-17)

> Notes are in English and in your own words. Read in full as raw HTML converted to text; the images and charts are not in the text. The post is the first of a series; hardware details are in a later post that was not read.

## Key points

- (Daily statistics) One sample day (February 9, 2016) is given with the change since 2013: about 209 million HTTP requests to the load balancer, 66 million of them page loads, 505 million SQL queries from HTTP requests, about 5.8 billion Redis hits, 17 million Elasticsearch searches, 22.7 ms average for question page renders (19.1 ms inside the web framework), and roughly 1.2 TB of HTTP response traffic. Dividing the requests by 86,400 seconds gives about 2,400 per second as a daily average (my arithmetic; the post gives no peak figure).
- (Daily statistics, tuning) The author credits a big drop in processing hours to a hardware upgrade in 2015 plus a lot of performance tuning in the applications, and repeats "performance is a feature".
- (Hardware list) The whole fleet at the time: 4 SQL Server machines, 11 IIS web servers, 2 Redis servers, 3 tag engine servers, 3 Elasticsearch servers, 4 HAProxy load balancers, plus network gear. Everything is redundant, with a second data center as a doubly redundant copy.
- (Hardware list, single-server statement) The author says that after the optimizations only 1 web server is really needed, that this has been tested by accident a few times, and adds that it works but is not a good idea. This is the only single-server claim in the post, and it is about the web tier only.
- (Web Tier) Nine "primary" web servers serve the main sites and 2 serve the dev and meta sites. The Q&A application is multi-tenant, so one application pool on one server could serve all the Q&A sites. A utilization chart (not in the text) is described as showing the web tier as heavily over-provisioned; the three reasons the author promises to explain later are rolling builds, spare headroom and redundancy.
- (Service Tier) A smaller group of servers runs shared internal services (the tag engine, a recommendations API); three instances are enough here, because loading data on every web server would multiply the work.
- (Cache) Redis does about 160 billion operations a month with each instance under 2 percent CPU. A two-level cache: a local in-process cache on each web server as L1 and Redis as L2, with a message channel to clear L1 on other servers when one deletes a key. The main Redis servers have 256 GB RAM with about 90 GB used.
- (Websockets) Peak load holds about half a million open websocket connections, served from the web tier and preferred over polling for efficiency.
- (Databases) SQL Server is the single source of truth; Redis and Elasticsearch are derived from it. Two clusters, each one primary taking almost all the load plus replicas (one in the second data center), asynchronous replication. Servers have 384 or 768 GB RAM, 4 to 6 TB PCIe SSD and 16 to 24 cores. The author prefers to keep database CPU low. Plain queries with a thin ORM, one stored procedure.
- (Libraries) A list of the team's open-source libraries (not relevant).

## Citable numbers & facts

| Fact | Location | Context note |
| --- | --- | --- |
| 209,420,973 HTTP requests and 66,294,789 page loads in one day (2016-02-09) | Daily statistics | Average about 2,400 requests/s and about 770 page loads/s (my division) |
| Fleet: 11 web, 4 SQL, 2 Redis, 3 tag, 3 Elasticsearch, 4 HAProxy | Hardware list | 2016 |
| Only 1 web server needed, tested by accident, "not a good idea" | Hardware list | Web tier only |
| Redis: about 160 billion operations a month, CPU under 2% per instance | Cache and Pub/Sub | |
| DB servers 384 or 768 GB RAM, 4 to 6 TB PCIe SSD | Databases | Single primary per cluster handles nearly all load |

## Relevant to concepts

- `app-plus-database`: evidence that a small number of well-tuned, big machines with one primary database serves very large traffic, so a single server plus a database goes far. It is NOT a single-server case study: the fleet has many machines and full redundancy. It does not convert users to requests per second.
- `single-machine-limits` and `capacity-headroom`: the stated reasons for over-provisioning (rolling builds, headroom, redundancy) and the practice of keeping CPU low.
- Unit 2 caching: L1/L2 cache with invalidation messages.

## Warnings

- 2016 data and Windows/.NET stack; hardware numbers are old.
- Single-server evidence: only the one-web-server sentence and the near-single database primary; everything else is a redundant multi-server fleet in two data centers.
- First-person account, not audited; no per-request cost figures or peak numbers.
- No license stated; rewrite only.
