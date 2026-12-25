# Wave: entry 1891 (2026-12-25)

## 1891. kv cache quantization degrades long-context more than weight quantization at the same bit width: kv8 causes notable loss on long texts for llama-family models while kv4 is lossless for mistral — sensitivity is architecture-specific — long-context evaluation — https://proceedings.mlr.press/v235/li24bb.html
- Grade: A (peer-reviewed systematic evaluation)
- Bucket: model-runtime. Long-context sensitivity inversion quantified: at 4k+ tokens the kv cache becomes the quality-critical component, more sensitive than weights, and the tolerance ordering is model-family specific (mistral tolerant, llama-family fragile). Under 4k almost everything is lossless — so the context length you serve changes which quantizations are safe. Another measured case where the optimum is a joint function of workload dimensions.
