# Wave: entry 9995 (2026-12-26)

## 9995. Empirical study of conversational memory retrieval under history-content budgets of 512-8192 tokens on LongMemEval and LoCoMo: cross-encoder reranking of a hybrid candidate pool improves answer accuracy over full-ranking selection by 22.6 and 11.0 percentage points at the tight 512-token budget — but supervised fine-tuning establishes NO additional advantage over zero-shot reranking. Budget utilization is itself a failure mode: at 2048 tokens the top-50 pool underfills the budget, and expanding to top-100 improves accuracy 60.0 to 66.0 percent and utilization 76.7 to 99.8. Memory-system design dominates memory-model training: candidate availability and budget utilization are first-order levers that learned rerankers cannot substitute for, and the tight-budget regime — the consumer deployment regime — is exactly where pool construction matters most. Token budgets make memory retrieval a knapsack problem, and methods evaluated at loose budgets measure the easy case. https://arxiv.org/abs/2612.40094

- Grade: A-
- Bucket: memory-hierarchy
