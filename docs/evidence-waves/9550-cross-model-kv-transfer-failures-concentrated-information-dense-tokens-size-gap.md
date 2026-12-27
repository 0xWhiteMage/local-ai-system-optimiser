# Wave: entry 9550 (2026-12-26)

## 9550. Cross-model KV-cache reuse analysis: model switches and cascade escalations force the receiving model to prefill entire contexts from scratch because KV caches are model-specific; closed-form linear maps can translate caches within a family, but transfer accuracy degrades as the model-size gap widens, and the failures concentrate in a small subset of information-dense tokens — selective recomputation of those positions bridges most of the gap, meaning cross-model cache reuse is a targeted-repair problem rather than an all-or-nothing one. https://arxiv.org/abs/2610.11358

- Grade: A-
- Bucket: memory-hierarchy
