# Wave: entry 1909 (2026-12-25)

## 1909. tensor parallelism pays a 2-4x first-token penalty against pipeline parallelism even on 100gbe: per-token collectives, not bandwidth, dominate — engine choice depends on operating point not peak — agentic-inference measurement — https://dl.acm.org/doi/pdf/10.1145/3820355.3820384
- Grade: A- (controlled 90-cell measurement across three engines)
- Bucket: distributed-inference. The parallelism-inversion quantified on consumer hardware: ttft gaps widen with concurrency (2.77x-3.90x at c=64) because collective latency per token dominates. Asymmetric layer splits mirroring memory ratios beat even splits 12-17%. No engine wins overall — sglang peaks raw throughput, vllm leads goodput within slo. Engine selection is an operating-point function even at fixed hardware, reinforcing the engine-dominated evidence line.
