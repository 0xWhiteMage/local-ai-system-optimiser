# Wave: entry 2909 (2026-12-26)

## 2909. constrained decoding throughput differs 100x across frameworks: mask computation implementation dominates structured output cost — json schema enforcement overhead varies by orders of magnitude — measurement — https://arxiv.org/abs/2506.01151

- Grade: B+ (measurement)
- Bucket: serving. Structured-output cost is implementation-determined not intrinsic: the same constraint enforcement ranges from negligible to dominant depending on the framework's mask computation. Agentic workloads relying on structured output inherit a framework-choice performance multiplier invisible in model benchmarks. The overhead can even be negative-cost: constrained decoding shortens outputs by construction.
