# Wave: entry 5821 (2026-12-26)

## 5821. empirical vllm memory profiling shows activation memory constant per model type independent of batch or context with cuda graph capture sometimes freeing memory and kv cache dominating small model footprints making capacity arithmetic model class specific — controlled empirical profiling — https://github.com/llm-d-incubation/llm-d-planner/blob/main/docs/empirical-vllm-memory-results.md

- Grade: B+ (controlled measurement)
- Bucket: engine-evidence. Memory anatomy exact: activation memory batch invariant and cuda graphs memory negative in some cases making gpu memory utilization heuristics model class dependent — capacity planning evidence.
