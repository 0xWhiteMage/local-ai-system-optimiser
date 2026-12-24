# Wave: entry 1424 (2026-12-24)

## 1424. decode matmul efficiency is fragment-quantized: hopper bf16 gmma executes fixed 64-row fragments so small batches fill a fraction of each — kernel-internal ceiling — https://arxiv.org/abs/2609.12923
- Grade: A- (counter-validated kernel analysis)
- Bucket: kernels. A kernel-internal utilization ceiling: Hopper's GMMA units execute fixed 64-row matrix fragments — decode batches of 1-8 rows fill a small fraction of each fragment regardless of how well the rest of the system is tuned. Small-batch decode inefficiency is hard-quantized into the matrix-unit geometry: no amount of scheduling overhead reduction fixes fragment underfill.
