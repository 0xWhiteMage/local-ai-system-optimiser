# Wave: entry 3745 (2026-12-26)

## 3745. 4-bit quantization degrades long-context accuracy up to 59 percent but the effect is model-dependent: qwen-72b remains robust where llama-70b drops 32 percent on identical tasks and methods — measurement — https://arxiv.org/html/2505.20276v3

- Grade: A- (systematic evaluation)
- Bucket: kv-cache. The quantization robustness variance documented across 9.7k examples: tolerance is a model property not a method property so quantization safety cannot be assumed from method-level benchmarks — each model requires individual validation. 8-bit preserves accuracy within 0.8 percent broadly but 4-bit is a per-model gamble. Quantization deployment requires per-model evidence.
