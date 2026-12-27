# Wave: entry 9246 (2026-12-26)

## 9246. Intra-request branch parallelism: eager admission inflates the shared decode step degrading co-batched requests (branch externality) while fixed caps forgo throughput; safe width depends on batch composition, context lengths, and accumulated slack — all continuously changing; branch scheduling decouples compute from memory since branches share prefix KV, so width adjustment needs no memory reclamation. https://arxiv.org/abs/2605.06914

- Grade: A-
- Bucket: memory-hierarchy
