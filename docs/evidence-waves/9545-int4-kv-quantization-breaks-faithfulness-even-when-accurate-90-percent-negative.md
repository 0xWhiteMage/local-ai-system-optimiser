# Wave: entry 9545 (2026-12-26)

## 9545. RAG quantization audit on Qwen2.5-7B: accuracy and faithfulness are not equivalent — a model can produce correct answers no longer supported by the retrieved context; under INT4 KV-cache quantization, even among answers that remain factually correct, over 90% of faithfulness changes are negative, so accuracy metrics are blind to the grounding regression, and the harm grows with noisy retrieval and more retrieved chunks while INT8 stays near-lossless. Compressed caches must be audited for faithfulness separately from accuracy before deployment. https://arxiv.org/abs/2608.30996

- Grade: A
- Bucket: quantization-compression
