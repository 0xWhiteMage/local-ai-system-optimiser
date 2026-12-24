# Wave: entry 1284 (2026-12-24)

## 1284. throughput plateaus at a fraction of kv cache capacity: opt-1.3b reaches near-maximum throughput with only 40 percent of its cache — memory gap study — https://arxiv.org/html/2503.08311
- Grade: A- (controlled vllm online/offline comparison)
- Bucket: memory-efficiency. Serving frameworks allocate maximum KV memory wastefully: throughput plateaus at a knee-point — OPT-1.3B needs only 40% of its KV cache for near-maximum throughput — and beyond the knee, additional batch capacity yields marginal throughput at large memory cost. Default max-memory allocation is measured-inefficient: right-sizing KV allocation frees memory without throughput cost.
