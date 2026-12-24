# Wave: entry 1341 (2026-12-24)

## 1341. kv quantization moves the retrieval cliff inward 2-3 fold and costs more memory than fp16 in the tested implementation — length not bit width — neurips study — https://neurips.cc/virtual/2026/loc/atlanta/173781
- Grade: A (peer-reviewed, 190 logged runs, full-precision baseline feasible)
- Bucket: kv-quantization. The KV-quantization reality check: retrieval fails as a context-length cliff, and quantizing the cache moves the cliff inward 2-3x (Qwen: 96K FP16 vs 32K quantized) — while int8 and int4 produce nearly identical pass/fail patterns. Worse, the tested implementation's peak memory was HIGHER under quantization than FP16 in all 24 configurations (by 1-28 GB) with prefill throughput halved at 128K: the compression did not pay for itself anywhere. Corroborates the KV-compression production refutation from the accuracy side.
