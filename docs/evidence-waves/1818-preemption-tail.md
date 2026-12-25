# Wave: entry 1818 (2026-12-25)

## 1818. preemption cost concentrates in the tail: kv-cache swapping accounts for 59.9 percent of p99 latency in priority-driven serving while p95 stays near zero — fastswitch measurement — https://arxiv.org/abs/2411.18424
- Grade: A- (controlled measurement)
- Bucket: scheduling. Priority preemption's cost distribution measured: median users never see it, but the tail doubles — p99 latency 1.6x p50, p99.9 nearly 2x total inference time. The cost scales with context length and preemption frequency, so fairness mechanisms are a tail-latency budget decision, not a free scheduling upgrade. Relevant wherever preemption-like priorities are considered for co-located inference.
