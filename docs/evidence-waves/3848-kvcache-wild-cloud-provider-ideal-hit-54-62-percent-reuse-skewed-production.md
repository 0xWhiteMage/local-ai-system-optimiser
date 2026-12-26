# Wave: entry 3848 (2026-12-26)

## 3848. first production kv cache characterization at a large cloud provider: ideal hit rates reach 54-62 percent but reuse is skewed across requests with single-turn reuse as important as multi-turn — measurement — https://www.usenix.org/system/files/atc25-wang-jiahao.pdf

- Grade: A+ (production fleet characterization)
- Bucket: kv-cache. Production cache economics quantified: the addressable caching opportunity is large but the realized hit rate depends on eviction policy against the skewed reuse distribution — eviction improvements yield 1-24 percent hit increases and 29-42 percent queued ttft reductions. Cache management is workload-distribution-shaped. Production reuse patterns differ from synthetic benchmark assumptions.
