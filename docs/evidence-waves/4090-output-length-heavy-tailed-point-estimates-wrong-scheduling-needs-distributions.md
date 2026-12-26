# Wave: entry 4090 (2026-12-26)

## 4090. llm output length follows a heavy-tailed log-t distribution making point estimates structurally wrong for scheduling: uncertainty-aware prediction reduces per-token latency 4.73x versus fcfs — measurement — https://proceedings.mlr.press/v306/zheng26ae.html

- Grade: A (peer-reviewed measurement)
- Bucket: serving. The output length distribution documented: generation length is stochastic and heavy-tailed meaning any single-value prediction is systematically wrong making scheduling a distributional decision problem — length prediction is uncertainty quantification not estimation. Sjf needs distributions not numbers. Scheduling under uncertainty is the real problem.
