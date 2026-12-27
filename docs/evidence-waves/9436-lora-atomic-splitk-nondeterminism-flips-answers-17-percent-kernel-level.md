# Wave: entry 9436 (2026-12-26)

## 9436. LoRA serving nondeterminism measurement: Split-K kernels combining partial results with floating-point atomic additions produce different outputs in 97.61% of identical-input replay comparisons in vLLM, changing generated text in 17.30% of GSM8K and 14.96% of MBPP comparisons — sometimes altering task correctness; the numerical noise propagates through the KV cache into token decisions, so stock multi-adapter serving is silently nondeterministic even at temperature zero. https://arxiv.org/abs/2611.10334

- Grade: A
- Bucket: correctness
