# Wave: entry 3645 (2026-12-26)

## 3645. gqa models require only 4x hbm equivalent cache capacity to reach ideal hit rates in production traces: the caching memory requirement is modest making remote tiers unnecessary for most deployments — measurement — https://www.usenix.org/system/files/atc25-wang-jiahao.pdf

- Grade: A+ (production cloud measurement)
- Bucket: kv-cache. The cache-capacity requirement quantified at production scale: because reuse concentrates in a small working set the memory needed for ideal caching is a small multiple of gpu memory — cache hierarchy complexity is often unnecessary. Validates the skew-exploitation findings. Capacity planning should target the working set not the corpus.
