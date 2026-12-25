# Wave: entry 2175 (2026-12-25)

## 2175. flashattention reads 4.3-8.7x more kv cache than theoretically necessary: one-query-per-cta packing reloads shared prefixes from global memory — redundancy measured against theoretical minimum — kernel analysis — https://arxiv.org/abs/2511.22333
- Grade: A- (kernel-instrumented measurement)
- Bucket: gpu-inference. Even the flagship attention kernel wastes most of its memory traffic in batched decode with shared prefixes: the packing paradigm reloads shared kv per query instead of once. Memory-bandwidth-bound decode is paying a 4-8x traffic tax in exactly the production serving shape (shared system prompts). Kernel-level headroom remains large — the bandwidth wall is partly self-inflicted.
