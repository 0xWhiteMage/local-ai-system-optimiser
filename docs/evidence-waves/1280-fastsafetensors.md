# Wave: entry 1280 (2026-12-24)

## 1280. fastsafetensors loading speedups 4.8x+ with numa-awareness mattering at scale — arxiv loading optimization — https://arxiv.org/html/2505.23072
- Grade: A- (controlled multi-model multi-GPU measurement)
- Bucket: model-loading. Model deserialization is far from storage-bound: default safetensors loading achieves a fraction of aggregate NVMe bandwidth because the deserializer doesn't scale. NUMA-aware parallel loading delivers 4.8x+ speedups — model loading time is software-architecture bound, not hardware bound, and the gap grows with model size.
