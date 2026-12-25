# Wave: entry 1861 (2026-12-25)

## 1861. quantization format choice is load-regime-dependent: w4a16 wins memory-bound low load but saturates first and falls below bf16 at high load due to dequantization overhead; int8 keeps the highest saturation throughput — serving bottleneck analysis — https://doi.org/10.1016/j.neucom.2026.135716
- Grade: A (systematic measurement across gpu generations and loads)
- Bucket: engine-compatibility. The quantization inversion quantified: the format that wins at batch-1 loses at production batch — deeper quantization cuts memory traffic but adds compute overhead, so it inverts exactly when the bottleneck shifts from bandwidth to compute. There is no best format, only best-format-for-load-regime. fp8 w8a8 measured lossless across the llama family; kv fp8 halves cache memory independent of weight format. Deployment consequence: quantization decisions must be re-evaluated when concurrency changes.
