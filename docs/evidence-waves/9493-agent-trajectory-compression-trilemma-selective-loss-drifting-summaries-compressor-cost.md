# Wave: entry 9493 (2026-12-26)

## 9493. Agent context-management analysis: the three compression strategies for ever-growing agent trajectories each fail structurally — selective context compression loses global information, recursively rewriting the summary leads to semantic drift over many iterations, and recompressing the full history shifts the ever-growing cost onto the compressor model itself; prefix caching cannot help because it reuses computation without preventing context growth, so long-horizon agent memory has no zero-cost compression point. https://arxiv.org/abs/2611.30412

- Grade: A-
- Bucket: memory-hierarchy
