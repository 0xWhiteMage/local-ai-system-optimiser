# Wave: entry 9894 (2026-12-26)

## 9894. HPC-Ops Top-K analysis of sparse-attention score selection: standalone exact Top-K must process materialized score rows whose length grows with context — production radix selectors discover their first actionable boundary only after a complete-row pass, forcing ANOTHER row-scale traversal before exact refinement, so the selection stage itself is O(context) even though the attention it enables is not. Sample-guided selection with exact certification outperforms the fastest verified exact baseline 1.29-1.75x across 20 configurations, with sampling controlling common-path work but never correctness. Sparse attention does not escape linear scanning by construction: every exact-selection implementation pays hidden row-scale passes that dominate at long context, so the asymptotic advantage of sparsity is partly eaten by the selection machinery. Index-scanning costs must be measured and optimized, not assumed away — the algorithmic win is real only when the selection path is co-designed. https://arxiv.org/abs/2609.08450

- Grade: A-
- Bucket: memory-hierarchy
