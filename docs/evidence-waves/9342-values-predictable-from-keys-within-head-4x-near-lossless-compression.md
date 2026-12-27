# Wave: entry 9342 (2026-12-26)

## 9342. KV cache internal redundancy: within each attention head, values are largely predictable from their corresponding keys — a lightweight per-head predictor fitted at test time with residuals stored only for worst-reconstructed tokens gives 4x near-lossless value compression; key-value asymmetry is an exploitable compression axis beyond token/layer/precision redundancy. https://arxiv.org/abs/2611.07025

- Grade: A-
- Bucket: quantization
