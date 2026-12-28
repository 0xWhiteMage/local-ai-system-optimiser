# Wave: entry 9820 (2026-12-26)

## 9820. REFORGE generative-recommendation serving analysis: KV cache optimisations developed for LLM serving rely on shared or similar content across requests and do not capture the heterogeneous structure of recommendation-history KV caches — the techniques fail to transfer because the reuse assumption embedded in them is workload-specific, not universal. Even within the same architectural family (transformer KV caching), optimisations encode implicit workload structure: what wins for chat-prefix-sharing loses where histories are user-heterogeneous and the action/item asymmetry dominates. The correct design (intra-user action-KV reuse plus selective item-KV recomputation) is invisible to LLM-derived intuition. Workload-specific measurement, not technique transplantation, must drive memory-hierarchy design for every new serving domain. https://arxiv.org/abs/2612.40988

- Grade: A-
- Bucket: memory-hierarchy
