# Wave: entry 3860 (2026-12-26)

## 3860. ttft is minimized at maximum concurrency while tpot degrades linearly with it: the end-to-end latency is convex with a sweet spot because queueing and bandwidth saturate in opposite directions — measurement — https://arxiv.org/html/2605.19775

- Grade: B+ (controlled measurement)
- Bucket: serving. The concurrency tradeoff formalized: high concurrency drains the admission queue but kv saturation triggers preemption and bandwidth contention — the optimal operating point is interior not extreme. Serving capacity is not monotone in any single configuration dimension. Convexity means tuning exists but is load-dependent.
