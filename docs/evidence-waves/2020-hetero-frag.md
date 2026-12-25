# Wave: entry 2020 (2026-12-25)

## 2020. heterogeneous models break homogeneous kv allocators: memory waste up to 79.6 percent when vision and text tokens share one layout — sliding-window hybrids waste 25-56 — jenga measurement — https://arxiv.org/abs/2503.18292
- Grade: A- (peer-reviewed measurement)
- Bucket: kv-cache. The fragmentation problem reopens with multimodal and hybrid-architecture models: even paged attention wastes most memory when layer types differ. Memory efficiency is architecture-version-dependent — each new model family can invalidate the engine's allocator assumptions. Capacity planning on heterogeneous architectures must measure, not extrapolate from dense-text-model numbers.
