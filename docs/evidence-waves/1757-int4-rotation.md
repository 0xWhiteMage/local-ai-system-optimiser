# Wave: entry 1757 (2026-12-24)

## 1757. naive int4 kv quantization collapses to near-zero on real benchmarks, but block-diagonal rotation recovers most accuracy: block size 64 already sufficient — saw-int4 unified protocol measurement — https://arxiv.org/pdf/2604.19157.pdf
- Grade: A- (controlled multi-benchmark measurement)
- Bucket: kv-cache. The 4-bit collapse reproduced and mechanised: channel-wise outliers are the killer, and rotation mixing suppresses them. Quantization viability is a transform-property not a bit-width-property — the same bits work or fail depending on the rotation. Engine implementations differ in exactly this dimension, so cross-engine KV-quant comparisons are transform comparisons in disguise.
