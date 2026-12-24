# Wave: entry 1311 (2026-12-24)

## 1311. flashattention io-analysis: attention speed is bounded by hbm accesses not flops; tiling makes it optimal for a range of sram sizes — canonical paper — https://arxiv.org/abs/2205.14135
- Grade: A (peer-reviewed, canonical)
- Bucket: attention-io. The canonical IO-aware attention result: standard attention is memory-bound not compute-bound — quadratic HBM accesses dominate — and IO-aware tiling with recomputation achieves provably fewer HBM accesses (optimal for a range of SRAM sizes) yielding 2-4x wall-clock speedups. Attention performance is a memory-hierarchy problem: the compute was never the bottleneck.
