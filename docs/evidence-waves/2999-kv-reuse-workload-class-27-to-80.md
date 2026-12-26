# Wave: entry 2999 (2026-12-26)

## 2999. production aggregate kv reuse is 0.27 for chat, 0.50 for code, 0.80 for research workloads: cache value is workload-class-determined — reuse is bimodal all-or-nothing per request — production measurement — https://arxiv.org/abs/2610.22863

- Grade: A- (peer-reviewed production measurement)
- Bucket: serving. Cache architecture value depends entirely on what you serve: research agents reuse 3x more prefix than chat — the same cache investment yields nothing or everything. Multi-turn patterns produce bimodal hits: either the whole prefix or nothing, partial reuse rare. Capacity planning must model the workload class first, the cache second.
