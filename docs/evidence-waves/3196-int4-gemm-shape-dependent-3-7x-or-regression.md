# Wave: entry 3196 (2026-12-26)

## 3196. int4 quantization speedups are shape-dependent: 3.7x on wide ffn decode shapes while narrow projections regress when dequantization dominates — hardware-counter measurement — https://robertzhang.me/tiny-gemm/Tiny-GEMM.pdf

- Grade: B+ (controlled measurement)
- Bucket: quantization. The quantization-shape interaction quantified: the same bit-width helps or hurts within one model depending on matrix dimensions — dequantization cost is fixed per operation while bandwidth saving scales with width. Explains inconsistent quantization outcomes across models: shape distributions differ. Quantization benefit is a per-layer question, not a per-model one.
