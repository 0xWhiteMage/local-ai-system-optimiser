# Wave: entry 2577 (2026-12-25)

## 2577. sglang radix tree kv reuse versus vllm page flushing: traditional engines flush kv on request completion preventing cross request reuse — architectural survey — https://arxiv.org/abs/2505.01658
- Grade: B+ (survey analysis)
- Bucket: inference-architecture. The cache reuse architecture difference: whether kv survives request boundaries determines multi turn workload performance — engine selection matters most exactly for the conversational workloads users actually run. Radix cache reuse is structural capability not tuning — cannot be configured into an engine lacking it.
