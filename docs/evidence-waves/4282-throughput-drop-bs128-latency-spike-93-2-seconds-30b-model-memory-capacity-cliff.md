# Wave: entry 4282 (2026-12-26)

## 4282. throughput drops sharply at batch-128 for 30b model with latency spiking to 93.2 seconds: memory capacity cliff causes catastrophic degradation not gradual slowdown — measurement — https://dl.acm.org/doi/10.1145/3832810.3832894

- Grade: A- (controlled measurement)
- Bucket: serving. The memory cliff quantified: exceeding memory capacity causes 100x latency degradation not gradual slowdown making memory capacity a hard cliff — memory cliff is catastrophic. Latency explodes. Capacity is binary.
