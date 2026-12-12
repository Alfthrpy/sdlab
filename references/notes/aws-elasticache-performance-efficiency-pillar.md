---
source: aws-elasticache-performance-efficiency-pillar
read_by: agent
date: 2026-12-12
sections_read: ["PE 2: How are you distributing work across your ElastiCache cluster nodes? (in full)", "PE 1 and the rest of the page: skimmed"]
---

# Notes: Amazon ElastiCache Well-Architected Lens, Performance Efficiency Pillar

> Notes are in English and in your own words. Read as raw HTML converted to text. The page is a checklist, so the hot-key content is short.

## Key points

- (PE 2, question intro) How an application connects to the cache nodes affects scalability; the benefit stated is that work is spread over the available nodes so none sits idle while others are busy.
- (PE 2, endpoints) Clients should use the cluster's configuration endpoint (cluster mode) or the primary and reader endpoints (no cluster mode) rather than individual node addresses, so topology changes and read balancing work. For multi-node Memcached, use consistent hashing in the client library.
- (PE 2, rebalancing) In cluster mode you can move hash slots between shards to spread work. (My inference, not stated on the page: slot moves balance keys, so they cannot split the traffic of a single hot key; that is why the page's hot-key advice is key replication.)
- (PE 2, hot keys) The page recommends having a strategy to find and fix hot keys: a hot key degrades the node that holds it. Detection is offered through the engine's hot-keys scan, which requires an LFU eviction policy. Mitigation suggested: replicate the hot key under several key names on several primaries; this needs the client to write to all copies and to keep a list of the names to read from, because the engine will not do that by itself.
- (PE 2, big keys) A very large single key (a long list, stream or set) lives on one node and can use a disproportionate share of its network and memory, so spread data over many smaller keys where possible.
- (PE 2, client-side caching) Recent engine versions support server-assisted client-side caching, where the application keeps the value locally and is notified when it changes, which removes the network call for hot reads.

## Citable numbers & facts

| Fact | Location | Context note |
| --- | --- | --- |
| Hot-key detection needs an LFU max-memory policy | PE 2 | Engine-specific, valid for the Valkey/Redis engines named on the page |
| Key replication needs client-side logic (write to many, read from a list) | PE 2 | The server does not do it |

## Relevant to concepts

- `cache-stampede-hot-keys`: confirms the objective's mitigations (replicate the key, use a local cache) with a vendor's own wording and its advice is key replication; the course's own inference is that adding shards does not split the traffic of one hot key (not stated on the page). Pair with nishtala-memcache-nsdi13 (3.2.3, 3.3) for the reasoning and numbers.

## Warnings

- Thin: only a few sentences per point and no numbers, no worked example.
- Engine and version specific (ElastiCache for Valkey, Redis OSS, Memcached); the page is an AWS product checklist.
- No date and no license text found.
