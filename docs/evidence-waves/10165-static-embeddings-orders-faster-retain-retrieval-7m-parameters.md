# Wave: entry 10165 (2026-12-26)

## 10165. Static embedding models representing text as the mean of token vectors — no attention or feed-forward layers — are orders of magnitude faster than transformer encoders while retaining strong retrieval and similarity performance. The recipe: domain-specific greedy tokenizer, teacher-lookup initialization with PCA and SIF weighting, distillation from a transformer teacher, contrastive training with in-batch and domain-matched hard negatives, model averaging. blink-8M at 7.7 million parameters covers English, a 64M model covers 100-plus languages, a 16M model covers code retrieval — each outperforming existing similar-sized static embeddings. For retrieval-dominated workloads — RAG indexing, similarity search, routing — the transformer encoder is orders of magnitude of unnecessary compute: the representation needed is mean-poolable. Consumer-hardware evidence: a 7.7M-parameter retrieval model runs anywhere, making local-first RAG indexing essentially free on CPU. Embedding-model selection should start at static and climb only when measurement demands it. https://arxiv.org/abs/2612.40504

- Grade: A
- Bucket: memory-hierarchy
