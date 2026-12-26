# Wave: entry 4316 (2026-12-26)

## 4316. without the nvcc kernel cache cold start takes 62-70 seconds longer but the cache is reusable across models with identical kernel shapes: compilation caching is structural cold-start mitigation — measurement — https://arxiv.org/abs/2611.16180

- Grade: A- (controlled measurement)
- Bucket: serving. The compilation cache value quantified: kernel compilation dominates cold start when uncached but is cross-model reusable making warm caches structural — compilation dominates. Cache shares across models. Cold start is compile.
