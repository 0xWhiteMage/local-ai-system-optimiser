# Wave: entry 4367 (2026-12-26)

## 4367. 90 percent of kv cache blocks are never reused after 612 seconds in one production trace and after just 0.3 seconds in another: cache value lifetime is extremely short and trace-dependent — measurement — https://www.usenix.org/system/files/atc25-wang-jiahao.pdf

- Grade: A (production measurement, large cloud provider)
- Bucket: serving. The cache lifetime quantified: most cached kv state is worthless within seconds to minutes making cache capacity needs modest — blocks die fast. Lifetime is short. Eviction is easy but workload-shaped.
