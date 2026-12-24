# Wave: entry 1734 (2026-12-24)

## 1734. cpu decode lanes have per-component gaps: attention 11x slower than h20 on ddr5 while weight-streaming gemms only 2.6x and moe routing at parity — chorus measurement — https://cse.hkust.edu.hk/~weiwa/papers/chorus-atc26.pdf
- Grade: A- (peer-reviewed measurement)
- Bucket: cpu-offload. CPU-offload viability is per-layer-type, not per-model: DDR5's 10-20% of HBM bandwidth translates very differently across attention, GEMM, expert, and routing kernels. Attention's data layout amplifies the bandwidth gap 4x beyond the raw ratio. Offload placement decisions must be component-aware — corroborates the KV-offload findings with kernel-level mechanism.
