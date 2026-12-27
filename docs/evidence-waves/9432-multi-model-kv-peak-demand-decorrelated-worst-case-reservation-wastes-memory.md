# Wave: entry 9432 (2026-12-26)

## 9432. Multi-model serving evidence: because cold models rarely reach peak KV-cache demand at the same time, reserving worst-case KV capacity per model wastes GPU memory — the weights pool is static and model-determined while KV is transient and demand-determined, so a monolithic memory pool forces static weights to compete with dynamic KV; statistical multiplexing of KV across models recovers the waste. https://arxiv.org/abs/2606.24506

- Grade: A-
- Bucket: memory-hierarchy
