# Wave: entry 2913 (2026-12-26)

## 2913. imatrix improvement is most significant at low bits and marginal at q6: perplexity error reduced 31-46 percent at q2-q4, 17 percent at q5, nearly nothing at q6 — upstream measurement — https://github.com/ggml-org/llama.cpp/pull/4930

- Grade: A- (upstream measurement)
- Bucket: quantization. The repair-value gradient: importance matrices matter exactly where quantization hurts most — the lower the bits the more the repair recovers. At high bits the difference vanishes. Quantization enhancement is a low-bit technology: the capacity-constrained benefit most, the quality-first gain nothing.
