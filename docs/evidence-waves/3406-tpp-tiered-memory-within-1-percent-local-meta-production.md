# Wave: entry 3406 (2026-12-26)

## 3406. transparent page placement makes cxl tiered memory perform within 1 percent of all-local-dram ideal and 18 percent better than default linux across meta production fleet — production measurement — https://dl.acm.org/doi/10.1145/3582016.3582063

- Grade: A (peer-reviewed production measurement)
- Bucket: linux-memory. The tiering positive case at production scale: proactive demotion plus prompt promotion recovers nearly all the bandwidth cost of slow memory — upstreamed into linux 5.18. New allocations get fast memory because cold pages are moved aside in advance. But see the replication failure: benefits depend on correct migration decisions.
