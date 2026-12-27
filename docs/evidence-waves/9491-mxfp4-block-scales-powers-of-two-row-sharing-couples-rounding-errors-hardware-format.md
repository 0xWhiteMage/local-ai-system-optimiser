# Wave: entry 9491 (2026-12-26)

## 9491. MXFP4 hardware format constraint analysis: E8M0 block scales are restricted to powers of two, and sharing one macro scale factor per output row couples rounding errors across all MXFP4 groups in that row — errors across groups reinforce or cancel in the dot product, so per-group independent error analysis misjudges row-level output error; kernel efficiency requires the rescale in the epilogue after the completed dot product, making the coupling a hardware-format consequence rather than an algorithmic choice. https://arxiv.org/abs/2612.40738

- Grade: A-
- Bucket: quantization-compression
