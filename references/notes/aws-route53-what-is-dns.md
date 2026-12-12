---
source: aws-route53-what-is-dns
read_by: agent
date: 2026-12-12
sections_read: ["What is DNS?", "DNS Basics", "Types of DNS Service", "How Does DNS Route Traffic To Your Web Application?", "Further Reading (links only)"]
---

# Notes: What is DNS? (Amazon Route 53 introduction)

> Notes are in English and in your own words. Whole explanatory part read from raw HTML converted to text; the long product, pricing and sign-up sections of the page were skipped.

## Key points

- (What is DNS) DNS maps human-friendly names to the numeric addresses machines use, answering queries; the page compares it to a phone book.
- (Types of DNS Service) Two roles. An authoritative service holds the real records for a domain and is the final word on them. A recursive resolver (often run by an ISP or a company network) is what clients actually ask; it does not own records, answers from its cache when it can, and otherwise queries authoritative servers for the client.
- (How Does DNS Route Traffic) Step-by-step lookup of www.example.com: the browser asks the resolver; the resolver asks a root name server, then a TLD server for the .com zone, which names the domain's authoritative servers; the resolver asks one of those and gets the IP address; it returns the address to the browser and caches it for a period set by the record's TTL; the browser then opens its connection to that address.
- (How Does DNS Route Traffic) The TTL is stated as the owner's choice and is the reason later lookups are faster.

## Citable numbers & facts

| Fact | Location | Context note |
| --- | --- | --- |
| Lookup chain: resolver, root, TLD, authoritative, then cache by TTL | How Does DNS Route Traffic To Your Web Application? | Nine numbered steps on the page, the last ones are HTTP |

## Relevant to concepts

- `dns-networking-basics`: the clearest free description found of authoritative versus recursive DNS and the root, TLD, authoritative walk, with TTL caching.

## Warnings

- Product page for Route 53: it is partly marketing, and the Route 53 specific parts (hosted zones, console) should be ignored. The DNS description itself is standard.
- No author or date on the page; no license, copyright line says all rights reserved.
- Does not cover DNS failure modes, negative caching, record types in detail, or DNS-based load balancing; the SRE book chapter 19 (sre-book-load-balancing-frontend-ch19) covers DNS load balancing limits.
