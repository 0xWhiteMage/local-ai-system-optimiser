# Wave: entry 2341 (2026-12-25)

## 2341. kv quantization errors accumulate across layers and timesteps: quantized attention output feeds forward into subsequent kv — compounding with sequence length — mechanism measurement — https://arxiv.org/abs/2606.03458
- Grade: A- (controlled mechanism measurement)
- Bucket: quantization. The kv-quality mechanism that explains the long-context collapse: quantization error isn't static — it feeds forward through subsequent layers and amplifies with generation length. Static benchmarks systematically underestimate decode-time degradation. Explains why int4-kv looked free on short evals but collapses on reasoning tasks: the error structure is temporal. Quantization evaluation must measure accumulated not static error.
