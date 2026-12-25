# Wave: entry 1967 (2026-12-25)

## 1967. fused compressed-domain attention wins scale super-linearly with context: 48x at 128k because dequantize-then-attend materializes the full matrix — memory traffic reduction compounds — metal kernel measurement — https://arxiv.org/abs/2604.16957
- Grade: A- (controlled kernel measurement)
- Bucket: apple-silicon. Kernel fusion economics at long context: avoiding materialization is worth more the longer the context — implementation details dominate asymptotically, not just proportionally. The gap between naive and optimized implementations widens with scale, meaning engine quality matters more for the workloads that are hardest. Hardware-side tuning cannot close a 48x implementation gap.
