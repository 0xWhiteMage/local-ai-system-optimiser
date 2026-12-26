# Wave: entry 3977 (2026-12-26)

## 3977. int4 decode kernels speed up wide ffn shapes up to 3.7x while narrow kv projections regress because dequantization dominates: quantization benefit is layer-shape-dependent within a single model — measurement — https://robertzhang.me/tiny-gemm/Tiny-GEMM.pdf

- Grade: B+ (controlled measurement)
- Bucket: serving. The quantization shape dependence quantified: within one model some layers benefit and others regress making uniform quantization a per-layer compromise — kernel-level mixed precision decisions are shape-arithmetic. Quantization granularity matters. Layer width determines dequant amortization.
