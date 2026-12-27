# Wave: entry 9464 (2026-12-26)

## 9464. MoE serving structural evidence: attention latency scales with KV cache size while MoE communication latency scales with batch size — binding each request attention, communication, and cache to a single instance cannot balance both simultaneously, producing expert-parallel stragglers and fragmenting KV memory across instances; the imbalance is structural in the binding, not fixable by scheduling within it. https://arxiv.org/abs/2605.21100

- Grade: A-
- Bucket: memory-hierarchy
