# Wave: entry 1877 (2026-12-25)

## 1877. vllm wastes 38.2 percent of kv cache memory on sliding-window models because it fails to free cache for tokens outside the window — jenga measurement — https://arxiv.org/abs/2503.18292
- Grade: A- (controlled measurement)
- Bucket: memory-management. Engine-level memory waste quantified: over a third of the kv pool can be dead allocation on sliding-window architectures — invisible to operators who sized capacity from model specifications. Memory waste is engine-version-and-model-architecture-dependent: capacity planning from parameter counts alone is structurally wrong. Fragmentation-aware safety buffers now appearing in vllm itself because profiling in a clean allocator state does not represent fragmented production reality.
