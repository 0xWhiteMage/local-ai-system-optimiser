# Wave: entry 1342 (2026-12-24)

## 1342. long-context quantization losses are method-and-model specific: 8-bit costs 0.8 percent on average but 4-bit up to 59 percent — systematic evaluation — https://arxiv.org/html/2505.20276v3
- Grade: A (systematic, 9.7K examples, five methods, five models)
- Bucket: quantization. The first systematic long-context quantization evaluation: 8-bit preserves accuracy (~0.8% average drop) but 4-bit causes substantial losses up to 59% on long-context tasks — and the effect is method-model-task specific (Qwen-72B robust under nf4 while Llama-70B drops 32% on the same task). Quantization decisions require task-specific evaluation; no bit-width is universally safe at long context.
