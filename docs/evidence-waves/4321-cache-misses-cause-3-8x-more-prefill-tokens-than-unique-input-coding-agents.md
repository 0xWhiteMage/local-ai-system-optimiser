# Wave: entry 4321 (2026-12-26)

## 4321. cache misses cause 3.8x more tokens to be prefilled than truly unique input tokens in coding agent workloads: prefix cache misses dominate prefill cost in production agentic serving — measurement — https://tracelab.cs.washington.edu/paper.pdf

- Grade: A- (production workload measurement)
- Bucket: serving. The prefill amplification quantified: cache misses multiply prefill work nearly 4x making cache retention the dominant prefill optimization — misses dominate. Unique input is minor. Eviction is expensive.
