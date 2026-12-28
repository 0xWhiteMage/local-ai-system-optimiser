# Wave: entry 10073 (2026-12-26)

## 10073. Cost-constrained retrieval-optimization measurement for retrieval-augmented generation: chunk utility is NON-MONOTONIC — adding more retrieved chunks can degrade generation quality — yet standard RAG treats budget exhaustion as the termination condition, maximally stuffing the context window. Chunks retrieved independently ignore redundancy and ordering relationships, and optimal retrieval configurations differ per query domain. Optimizing combination and order rather than maximizing count improves up to 30 percent over baselines. Context is a budget of attention, not a container to fill: the retrieve-everything-relevant heuristic systematically over-retrieves, and part of measured long-context degradation is self-inflicted retrieval bloat rather than model incapacity. Retrieval quality metrics measuring recall of individual chunks miss the interaction structure — redundancy between retrieved chunks is waste invisible to per-chunk scoring, and chunk ordering effects mean the same retrieval set is not the same prompt. https://arxiv.org/abs/2411.00744

- Grade: A-
- Bucket: memory-hierarchy
