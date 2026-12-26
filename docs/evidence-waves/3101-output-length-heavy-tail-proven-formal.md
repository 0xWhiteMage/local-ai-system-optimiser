# Wave: entry 3101 (2026-12-26)

## 3101. output lengths for identical prompts are formally heavy-tailed: p99/p50 ratio 10.77, top 10 percent of lengths accounting for 35.7 percent of total — termination-rate distribution analysis with proof — https://proceedings.mlr.press/v306/zheng26ae.html

- Grade: A (peer-reviewed with formal analysis)
- Bucket: serving. The scheduling uncertainty given a mathematical basis: output length variance is intrinsic to autoregressive termination, not noise — the p99/p50 spread is a property of the generation process itself. Prediction-based scheduling faces an information-theoretic ceiling. Capacity planning must assume heavy tails, not average lengths.
