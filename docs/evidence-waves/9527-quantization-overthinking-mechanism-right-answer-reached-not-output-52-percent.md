# Wave: entry 9527 (2026-12-26)

## 9527. Quantization reasoning-failure mechanism across math, coding, and science QA: aggressive post-training quantization reduces accuracy while increasing chain-of-thought length, and in up to 52% of quantized-model failures the model reaches the right answer in intermediate reasoning steps but does not output it as the final answer; positions with high KL divergence from the full-precision distribution correlate strongly with high next-token entropy, and at those positions quantized models disproportionately sample overthinking markers like wait, but, and alternatively — a training-free logit penalty on the markers cuts CoT length 12-23% while preserving or improving accuracy across 5 models and 3 quantization methods. Quantization damage concentrates at high-entropy decision points. https://arxiv.org/abs/2606.00206

- Grade: A
- Bucket: quantization-compression
