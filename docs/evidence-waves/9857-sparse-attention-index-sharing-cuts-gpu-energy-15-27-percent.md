# Wave: entry 9857 (2026-12-26)

## 9857. MLIPS measurement across three sparse-attention model families implemented in vLLM: layers searching for important keys independently duplicate the full-prefix scan, but broad top-M pools have substantially higher coverage than the overlap between final per-layer selections — so candidate search can be shared across layers while each layer keeps its own scoring and selection. Layerwise sharing gives 1.14-1.40x speedups and 14.8-27.4% lower GPU energy with observed accuracy changes of only -1.49 to +0.29 percentage points. Sparse attention pays the search cost redundantly per layer even though the search results are broadly shared: the index structure, not the attention computation, is the redundant work. Energy and speed gains come from deduplicating the indexing path, not from sparsifying further — algorithmic sparsity level unchanged. Another energy-side measurement confirming attention-mechanism overheads dominate in long-context serving. https://arxiv.org/abs/2610.27438

- Grade: A-
- Bucket: memory-hierarchy
