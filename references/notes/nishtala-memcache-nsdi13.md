---
source: nishtala-memcache-nsdi13
read_by: agent
date: 2026-12-12
sections_read: ["Abstract", "1 Introduction", "2 Overview", "3 In a Cluster: Latency and Load (3.1-3.3)", "4 In a Region: Replication (4.1-4.3)", "5 Across Regions: Consistency", "6 Single Server Improvements", "7 Memcache Workload", "8 Related Work", "9 Conclusion"]
---

# Notes: Scaling Memcache at Facebook (Nishtala et al., NSDI 2013)

> Notes are in English and in your own words. Read in full from the PDF text layer (pp. 385-398); figures are not in the text. Focus below is on what Unit 2 needs (leases, thundering herds, hot keys); other sections are summarized briefly.

## Key points

- (2 Overview) The workload is read-dominated (users read far more than they write) and data comes from several backends, so a demand-filled look-aside cache is used. Read path: ask the cache, on a miss query the database and put the result in the cache. Write path: update the database and then delete the cached key; the authors prefer delete over update because delete can be repeated safely. The cache may evict at any time because it is not the source of truth. They also treat the chance of reading slightly stale data as a tunable parameter in exchange for protecting the database.
- (3.1) A single page can need hundreds of cache reads (an average of 521 items for a popular page), so web servers talk to many cache servers at once. They limit simultaneous requests with a window that grows on success and shrinks on loss, much like TCP, because too many replies at once congest switches. Memcached servers do not talk to each other; the logic lives in stateless clients, which makes the servers simple.
- (3.2.1 Leases) Leases address two problems. A stale set: a slow client writes an old value into the cache after a newer delete. A thundering herd: a key with heavy reads and writes keeps being invalidated, so many reads fall through to the database at the same moment. On a miss the cache hands one client a token bound to the key; the set is accepted only with a valid token, and a delete invalidates outstanding tokens, which stops stale sets. To tame herds, the server issues a token for a key at most once in a time window (by default 10 seconds); other readers in the window get a "wait a moment and retry" reply, and usually find the value already there. For a week of keys prone to herds, the peak database load was 17K queries per second without leases and 1.3K with them; databases are sized for peak, so this is a capacity saving.
- (3.2.1 Stale values) For data where slightly old values are acceptable, a recently deleted item can be kept briefly and returned marked stale, so readers need not wait at all.
- (3.2.2 Pools) Different key families (different churn, miss cost, access frequency) are placed in separate pools so they do not evict each other; for instance frequently accessed keys with cheap misses in a small pool and rarely accessed expensive-miss keys in a big pool.
- (3.2.3 Replication within pools, the hot-key part) For a set of keys that are fetched in large batches, fit in one or two servers, and are requested at a rate far above one server's capacity, they replicate the keys instead of splitting them. The paper's arithmetic: a server holding 100 items that can answer 500K requests/s, each request asking all 100 keys; splitting the keys across two servers still sends each request to both, so both stay at the full request rate; replicating gives each replica half the requests. Clients choose a replica by their own address. Cost: invalidations must reach all replicas.
- (3.3 Handling failures) If a cache server is unreachable the extra database load can cascade. A small Gutter pool (about 1 percent of the servers) takes over for failed servers, with short expiry. The paper explains why not simply rehash the failed server's keys to the others: key popularity is skewed (one key can account for 20 percent of a server's requests), so whichever server inherits it may overload too. Gutter cut client-visible failures by about 99 percent and converted 10-25 percent of failures into hits.
- (4 Regions) Adding more web and cache servers does not fix everything: popular items stay popular and the network worsens, so the system is split into multiple frontend clusters sharing a storage cluster. Invalidations are driven from the database commit log by a daemon (so lost deletes can be replayed). Cold clusters are warmed from warm ones to avoid a miss storm when a new empty cache goes live (days of warmup shortened to hours), with a short hold-off on deletes to avoid race conditions.
- (5, 6, 7) Multi-region consistency uses markers for recent writes; single-server work covers locking, UDP and a slab allocator; workload data includes get latency and item sizes. Not needed for Unit 2.

## Citable numbers & facts

| Fact | Location | Context note |
| --- | --- | --- |
| Lease token issued at most once per key every 10 seconds by default | 3.2.1 | Facebook's default setting |
| Peak database queries on herd-prone keys: 17K/s without leases, 1.3K/s with | 3.2.1 | One week of data |
| One key may carry 20% of a server's request volume | 3.3 | Reason not to rehash keys of a failed server |
| Gutter is about 1% of servers; reduces client-visible failures about 99% | 3.3 | |
| Average 521 distinct cache items fetched for a popular page | 3.1 | Fan-out, 2013 |
| Replication example: 500K req/s server, 100 keys per request | 3.2.3 | Why splitting keys does not reduce per-server request rate |

## Relevant to concepts

- `cache-stampede-hot-keys`: leases with a token-rate limit are the paper's answer to a thundering herd (request coalescing with a cooldown); 3.2.3 and 3.3 explain why a hot key stays on one server and why replicating the key, not adding nodes, is the fix. `caching-basics`: demand-filled look-aside cache and delete-on-write.

## Warnings

- Facebook scale and memcached specifics; leases are a server feature, not something a plain Redis or memcached gives you out of the box.
- It uses "thundering herd" for a hot key that is written and read heavily, which is slightly different from the expiry-driven stampede in the Vattani paper; keep the two terms distinct in a lesson.
- The hot-key material is a few paragraphs; there is no detection method or modern local-cache discussion.
- Many sections are beyond Unit 2 and should not be taught to beginners.
