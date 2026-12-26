# Wave: entry 3468 (2026-12-26)

## 3468. int4 decode speedup spans 0.62x slower on narrow kv projections to 3.58x faster on wide ffn shapes because dequantization cost dominates small matmuls: benefits are shape-dependent — measurement — https://robertzhang.me/tiny-gemm/Tiny-GEMM.pdf

- Grade: B+ (controlled measurement)
- Bucket: quantization. The int4 kernel-level variance quantified: memory savings win on wide shapes while fixed dequantize overhead loses on narrow ones — the same model contains both. Weight-only int4 even slows mla absorbed projections. Quantization speed is a per-shape property not a per-model property.
