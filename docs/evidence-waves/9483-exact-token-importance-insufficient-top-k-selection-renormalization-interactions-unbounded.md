# Wave: entry 9483 (2026-12-26)

## 9483. Sparse attention selection impossibility result: even when each token importance score measures the exact downstream change caused by deleting that position alone, independent Top-K ranking fails because attention weights renormalize over the chosen set — a four-position construction makes the ranked pair incur 133.2× the KL divergence of the optimal pair and the gap is provably unbounded; exhaustive frozen-model audits of SmolLM2, Gemma, and Qwen confirm exact-singleton Top-4 leaves at least 10% relative improvement within fully enumerated pools in 55/60, 49/60, and 60/60 cases. Scoring quality cannot fix a selection rule that ignores interactions. https://arxiv.org/abs/2611.32324

- Grade: A
- Bucket: memory-hierarchy
