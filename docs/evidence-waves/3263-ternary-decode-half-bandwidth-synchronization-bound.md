# Wave: entry 3263 (2026-12-26)

## 3263. the fastest ternary llm runtime uses less than half of memory bandwidth on dual-socket servers: synchronization not weight placement is the binding constraint — measurement — https://arxiv.org/abs/2610.28620

- Grade: A- (peer-reviewed measurement)
- Bucket: cpu-inference. The synchronization ceiling quantified for bandwidth-light models: when weights are small enough that bandwidth should not bind, barrier costs dominate — multi-socket decode becomes coordination-limited. Explains why ternary and small-quant speedups disappoint on multi-socket hardware: the bottleneck moved from memory to synchronization. Weight placement is necessary but insufficient.
