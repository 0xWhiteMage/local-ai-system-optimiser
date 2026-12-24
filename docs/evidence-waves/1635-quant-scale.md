# Wave: entry 1635 (2026-12-24)

## 1635. long-context quantization degradation quantified across 9700 tests: int8 nearly lossless but 4-bit methods drop 1-7 percent on average with worst-case collapses to 59 percent — non-english degrades more — systematic evaluation — https://arxiv.org/html/2505.20276v3
- Grade: A (large-scale systematic evaluation)
- Bucket: serving-memory. The quantization accuracy tax is measured at scale: 8-bit methods statistically indistinguishable from BF16 on long-context tasks, but 4-bit loses 1-7% on average with catastrophic model-specific cases (59% on OneRuler for Llama-3.1-70B under BNB-nf4). Degradation worsens for non-English input. Quantization decisions are quality-budget decisions with model-specific tail risk — reinforcing advisory-only treatment.
