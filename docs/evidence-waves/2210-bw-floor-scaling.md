# Wave: entry 2210 (2026-12-25)

## 2210. hbm-bound prediction correct on l4 but overshoots on h100: achievable bandwidth floor fraction falls as peak bandwidth rises — 0.7-0.8 versus 0.21-0.31 — cross-hardware measurement — https://arxiv.org/abs/2605.30571
- Grade: A- (cross-hardware measurement)
- Bucket: gpu-inference. The bandwidth-efficiency scaling law: faster memory systems are harder to feed — high-end hardware achieves smaller fractions of its peak. Memory-bound decode predictions must use measured achievable bandwidth not spec sheets, and the correction grows with hardware tier. Benchmarking extrapolation across hardware generations is systematically wrong in a measurable direction.
