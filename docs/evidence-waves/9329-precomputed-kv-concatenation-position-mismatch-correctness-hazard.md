# Wave: entry 9329 (2026-12-26)

## 9329. Precomputed document KV reuse correctness hazard: KV caches computed independently per document cannot simply be concatenated — positional embeddings must be adjusted at inference to match global positions after concatenation, and cross-document self-attention is lost without repair; naive precomputed-KV RAG silently degrades accuracy. https://arxiv.org/abs/2502.16002

- Grade: A-
- Bucket: correctness
