# Wave: entry 4008 (2026-12-26)

## 4008. small-batch vlm decode issues 3268 kernel launches per token with launch overhead dominating computation: cuda graph capture plus operator fusion yields 11x speedup — measurement — https://doi.org/10.1109/aicas69579.2026.11761609

- Grade: A- (peer-reviewed measurement)
- Bucket: serving. The kernel-launch tax quantified at extreme: batch-1 decode is substantially a cpu-side dispatch workload with thousands of launches per token — decode optimization is partly eliminating the host runtime not the gpu math. Single-user decode is launch-bound. Cuda graphs are essential not optional.
