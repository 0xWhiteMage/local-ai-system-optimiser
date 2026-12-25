# Wave: entry 2398 (2026-12-25)

## 2398. decode speed is non-monotonic in quantization bitwidth: q5 k m and q3 k m measure slower than both q4 k m and q6 k — measurement — https://arxiv.org/abs/2612.23549
- Grade: B+ (measurement)
- Bucket: inference-architecture. The speed-quality decoupling documented: lower precision is not always faster — dequantization cost and kernel-path availability determine speed per format, not bits. Quantization choice cannot be reasoned from first principles: measure the specific format on the specific hardware. Replication of the format-specific kernel-path evidence.
