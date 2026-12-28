# Wave: entry 9955 (2026-12-26)

## 9955. Anchored Co-Evolution analysis of self-evolving RL across four backbones and ten benchmarks: self-evolving methods that generate their own problems lack reference answers, so existing frameworks use the Solver majority vote for pseudo-labels — but this signal often fails on hard boundary problems and TRAINS THE MODEL ON SHARED ERRORS. Consensus labeling re-imports correlated error: exactly where the problem is hardest, the majority is most likely wrong in a correlated direction, so majority vote anti-correlates with correctness at the boundary. Grounding labels in deterministic code execution rather than model consensus achieves highest average accuracy across seven math and three general reasoning benchmarks. Self-improvement loops need execution-anchored verification, not self-consistency: consensus measures agreement, and agreement on hard problems is evidence of shared bias rather than correctness. The verification asymmetry — code executes, prose does not — is the exploitable ground truth. https://arxiv.org/abs/2612.40227

- Grade: A-
- Bucket: correctness-validation
