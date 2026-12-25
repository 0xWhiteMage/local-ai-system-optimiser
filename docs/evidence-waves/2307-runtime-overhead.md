# Wave: entry 2307 (2026-12-25)

## 2307. runtime memory overhead is not kv cache: non-kv runtime memory 324-327 mb even for gpt-2 scale models — activation sums overestimate peak 9x because tensors don't coexist — profiling — https://github.com/JohnScheuer/gpu-memory-profiler
- Grade: B+ (systematic profiling)
- Bucket: methodology. The memory-anatomy correction: naive activation accounting overestimates peak memory massively — most tensors never coexist. The fixed runtime overhead is significant even for small models. Simple arithmetic (weights+kv) undercounts real memory need; the empirical overhead term is mandatory. Quantifies the gap between theoretical and actual capacity planning.
