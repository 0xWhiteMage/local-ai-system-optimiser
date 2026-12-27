# Wave: entry 9258 (2026-12-26)

## 9258. Chunked prefill fixed-size dilemma: small chunks protect decode latency but repeatedly pay launch overhead while large chunks improve prefill efficiency but create latency spikes — interior optimum; selecting the largest chunk predicted to finish before the earliest decode deadline provably maximizes prefill progress while preserving every deadline, no workload-specific tuning needed. https://arxiv.org/abs/2609.07883

- Grade: A-
- Bucket: memory-hierarchy
