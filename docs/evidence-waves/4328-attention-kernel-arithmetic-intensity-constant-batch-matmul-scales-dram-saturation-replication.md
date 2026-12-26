# Wave: entry 4328 (2026-12-26)

## 4328. batching increases arithmetic intensity of matrix multiplication but attention kernels remain nearly constant leading to dram saturation: attention is structurally unbatchable at the kernel level — measurement — https://arxiv.org/abs/2503.08311

- Grade: A- (controlled measurement, ncu profiled)
- Bucket: serving. The attention unbatchability replicated: attention arithmetic intensity is batch-invariant making dram saturation inevitable at scale — attention cannot batch. Matmul scales. Saturation is structural.
