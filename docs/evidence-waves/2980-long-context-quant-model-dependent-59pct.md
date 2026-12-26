# Wave: entry 2980 (2026-12-26)

## 2980. 4-bit quantization drops accuracy up to 59 percent on long-context tasks with model-dependent severity: qwen 72b robust under nf4 while llama 70b drops 32 percent on the identical task — 9.7k-example evaluation — https://arxiv.org/html/2505.20276v3

- Grade: A (peer-reviewed large-scale evaluation)
- Bucket: quantization. The method-model-task interaction quantified at scale: quantization outcomes are a three-way interaction where changing any factor reverses conclusions — aggregate quantization advice is meaningless. Language dependence adds a fourth axis: non-english inputs degrade worse. Deployment decisions require evaluating the exact model-method-task-language tuple.
