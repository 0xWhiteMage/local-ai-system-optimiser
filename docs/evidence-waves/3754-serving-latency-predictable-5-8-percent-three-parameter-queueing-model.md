# Wave: entry 3754 (2026-12-26)

## 3754. llm serving latency is predictable within 5-8 percent using a three-parameter queueing model: baseline iteration overhead plus per-token compute plus per-token kv access characterize a model-hardware pair — measurement — https://arxiv.org/html/2609.20957

- Grade: B+ (controlled measurement)
- Bucket: serving. The serving predictability documented: despite apparent complexity inference serving decomposes into few measurable parameters enabling accurate autoscaling — latency is not chaotic but parametric. Controllers using the model miss slo targets 1-in-127 cycles versus 27-in-128 for throughput-based autoscaling. Serving behavior is modelable.
