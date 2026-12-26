# Wave: entry 2907 (2026-12-26)

## 2907. llama.cpp upstream: sampling time sometimes non-negligible so now measured and reported separately — unaccounted time reported as total minus components — upstream observability — https://github.com/ggml-org/llama.cpp/pull/17382

- Grade: A- (upstream observability)
- Bucket: measurement-methodology. The upstream admission that unmeasured time hides costs: the engine added sampling timing because it was sometimes significant and previously invisible — observability precedes optimization. Unaccounted-time reporting is the correct pattern: residuals force honesty about what the instrumentation does not yet see.
