# Wave: entry 9546 (2026-12-26)

## 9546. KV-cache reuse measurement on Qwen3-4B: loading a precomputed document KV cache and continuing generation matches prefilling from scratch token-exactly — 24/24 greedy tokens and at the logits level with no accuracy cost; reuse is 9-50× cheaper in compute than prefill and the gap widens with length because prefill attention scales quadratically, so a single reuse pays back the precomputation; however shipping the cache fails because KV size approaches the document size class in transfer terms, so precomputed-cache economics depend on proximity of storage to compute rather than on reuse correctness. https://arxiv.org/abs/2606.13361

- Grade: A-
- Bucket: memory-hierarchy
