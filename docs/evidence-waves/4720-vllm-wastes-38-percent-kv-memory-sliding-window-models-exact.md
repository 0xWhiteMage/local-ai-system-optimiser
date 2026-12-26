# Wave: entry 4720 (2026-12-26)

## 4720. vllm wastes 38.2 percent of kv cache memory on sliding-window hybrid models because it fails to free outside-window tokens while heterogeneity-aware allocators reduce waste to 0.04 percent — measurement — https://dl.acm.org/doi/10.1145/3731569.3764823

- Grade: A- (peer-reviewed measurement)
- Bucket: serving. The allocator waste quantified: over a third of kv memory is dead weight on popular sliding-window models making memory management not capacity the binding constraint — 38% wasted vs 0.04%. engine-owned. fixable in-engine.
