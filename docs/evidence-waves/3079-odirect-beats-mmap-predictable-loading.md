# Wave: entry 3079 (2026-12-26)

## 3079. direct io outperforms mmap for model loading because mmap relies on page cache without consistent performance guarantees: predictability matters more than peak speed for serverless loading — measurement — https://arxiv.org/pdf/2401.14351v2

- Grade: A- (peer-reviewed measurement)
- Bucket: storage-io. The mmap loading caveat documented: mmap performance depends on cache state which varies with system history — the same loader is fast or slow depending on what ran before. Predictable cold-start requires bypassing the cache entirely. Replicates the cache-state dependency evidence: os-mediated io performance is history-dependent, which is unacceptable for latency-critical startup paths.
