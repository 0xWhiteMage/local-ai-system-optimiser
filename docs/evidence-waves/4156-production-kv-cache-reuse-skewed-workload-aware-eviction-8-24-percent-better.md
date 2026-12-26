# Wave: entry 4156 (2026-12-26)

## 4156. production kv cache reuse is skewed across requests with single-turn reuse as important as multi-turn: workload-aware eviction improves hit rates 8.1-23.9 percent over lru — measurement — https://www.usenix.org/system/files/atc25-wang-jiahao.pdf

- Grade: A+ (atc production measurement)
- Bucket: serving. The production cache characterization documented: reuse patterns are workload-skewed making uniform eviction policies suboptimal and cache management workload-dependent — cache policy must match traffic shape. Reuse is not uniform. Eviction quality is workload-shaped.
