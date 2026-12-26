# Wave: entry 3644 (2026-12-26)

## 3644. vllm and tensorrt-llm cache statistically identical fractions of input at every prefix length: cross-engine differences are per-request overhead not cache behavior with vl lm 8ms faster across the entire sweep — measurement — https://arxiv.org/html/2609.19657

- Grade: B+ (controlled measurement)
- Bucket: kv-cache. The cache-mechanism uniformity documented: independently designed implementations converge on the same hit rates because the reuse distribution is workload-determined — engine comparison of caching measures overhead not effectiveness. Caching is a solved problem with identical solutions; the differentiator is elsewhere.
