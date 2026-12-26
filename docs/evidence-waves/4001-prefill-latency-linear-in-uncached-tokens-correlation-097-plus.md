# Wave: entry 4001 (2026-12-26)

## 4001. prefill latency is linear in uncached token count with correlation coefficients of 0.971-0.991 across model sizes: prefill time is deterministic arithmetic enabling exact scheduling — measurement — https://arxiv.org/pdf/2512.01644

- Grade: A- (controlled measurement)
- Bucket: serving. The prefill determinism quantified: prefill cost is a nearly pure linear function of cache-miss tokens making ttft mathematically predictable from cache state — queueing behavior is the only stochastic element. Prefill is deterministic computation. Cache hit rate determines latency distribution.
