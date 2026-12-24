# Wave: entry 1469 (2026-12-24)

## 1469. moe quantization sensitivity diverges per-layer-type: attention projections and expert weights have distinct quantization characteristics requiring per-role precision — mlsys measurement — https://proceedings.mlsys.org/paper_files/paper/2025/file/9032e5c9ec394ce768a2fa9bdc56af6c-Paper-Conference.pdf
- Grade: A (peer-reviewed)
- Bucket: quantization. Why uniform quantization fails MoE models: dense layers and sparse expert layers trained on different token counts have divergent weight statistics — attention projections and expert weights quantize differently. Extreme quantization (sub-4-bit) causes non-negligible loss even with compensation. Quantization quality is architecture-internal: the layer's training role determines its numerical sensitivity.
