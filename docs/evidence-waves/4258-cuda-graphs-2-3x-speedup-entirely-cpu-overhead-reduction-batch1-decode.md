# Wave: entry 4258 (2026-12-26)

## 4258. cuda graphs achieve 2.3x speedup entirely from cpu overhead reduction at batch-1 decode: decode performance is cpu-dispatch-bound not gpu-compute-bound at single-user scale — measurement — https://fireworks.ai/research/cuda-graphs-pytorch-llm-inference

- Grade: A- (vendor measurement)
- Bucket: serving. The cuda graph mechanism quantified: batch-1 decode is cpu-bound not gpu-bound making host optimization the decode optimization — decode is cpu-dispatch-bound. Gpu waits for cpu. Host overhead dominates.
