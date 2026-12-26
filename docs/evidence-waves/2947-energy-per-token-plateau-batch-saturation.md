# Wave: entry 2947 (2026-12-26)

## 2947. energy per token drops with batch size then plateaus at utilization saturation while latency strictly increases: the efficiency-latency trade is structural, batch size moves along it rather than improving both — production-stack measurement — https://arxiv.org/html/2601.22076v2

- Grade: A- (peer-reviewed measurement)
- Bucket: power. The energy-batch frontier quantified: batching improves energy per token only until compute saturates — beyond that it buys nothing but latency. The frontier shape means every serving configuration is a point choice on a fixed tradeoff curve, not an optimization with a free lunch. Validates treating batch configuration as workload-shape decision rather than universal tuning.
