# Wave: entry 10241 (2026-12-26)

## 10241. Benchmark-construction analysis of time-series anomaly prediction across fifteen datasets and twelve methods: most anomalous steps in the standard benchmarks belong to an anomaly that has ALREADY STARTED — and no published method had ever been compared against simply holding the current detector score forward. The benchmark population measures continuation detection, not onset prediction: a task presented as forecasting is mostly persistence recognition, inflating every method whose output correlates with the present. The trivial baseline absence is the tell: when the obvious control is missing from twelve-method comparisons, the field's marginal contributions cannot be interpreted as forecasting skill. Matches the battery-input and GaussianCopula evidence — benchmark populations quietly define a different task than the one in the title, and the gap is only visible when someone runs the control nobody thought to include. Benchmark audits should always include the trivial-persistence control before crediting any method with prediction. https://arxiv.org/abs/2612.40842

- Grade: A
- Bucket: measurement-validity
