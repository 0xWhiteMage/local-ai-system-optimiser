# Wave: entry 3237 (2026-12-26)

## 3237. two-spark tp2 delivers median 1.59x peak throughput but favors low concurrency while replication wins high concurrency — nvfp4 reduces unloaded latency more than adding a second spark at bf16 — measurement — https://arxiv.org/abs/2611.20289

- Grade: A- (controlled measurement)
- Bucket: distributed. The definitive two-spark deployment measurement: clustering is a latency tool at low concurrency and a throughput tool only via replication at high concurrency — adding hardware does not have a single effect. Precision reduction beats hardware addition for latency. Validates cluster sizing as a workload-shape decision and quantization as the first lever.
