# Wave: entry 3884 (2026-12-26)

## 3884. preemption loss accounts for 70 percent of p99 per-token decode latency with individual requests losing 50 seconds to double preemption: the tail is made of preemptions — measurement — https://arxiv.org/abs/2406.03243

- Grade: A- (controlled measurement)
- Bucket: serving. The tail-composition finding: p99 decode latency is 3.8x p50 and preemption explains most of the gap — tail latency problems are memory-pressure problems because preemption is kv-capacity-driven. Tail optimization is memory optimization. Service smoothness is a capacity planning outcome.
