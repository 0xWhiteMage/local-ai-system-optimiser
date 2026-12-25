# Wave: entry 2407 (2026-12-25)

## 2407. benchmark warmup behavior is inconsistent across process executions: 2000 in-process iterations over 30 fresh executions reveal non-deterministic warmup states — measurement — https://arxiv.org/abs/1602.00602
- Grade: A (peer-reviewed measurement)
- Bucket: measurement-methodology. The warmup trap quantified: benchmarks do not reliably converge even after extensive warmup — some executions never reach steady state. Inference benchmarks inherit this: thermal state, memory layout, and frequency history make each run a draw from a distribution. Measurement must characterize distributions, not single values — replication of the variance-control evidence at the systems level.
