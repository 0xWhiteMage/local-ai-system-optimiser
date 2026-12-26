# Wave: entry 4580 (2026-12-26)

## 4580. swapping-induced stall time accounts for 59.9 percent of p99 latency in preempted serving with p99 approximately 1.6 times p50 making preemption the dominant tail-latency source — measurement — https://arxiv.org/html/2411.18424

- Grade: B+ (controlled measurement, vLLM)
- Bucket: serving. The preemption tail cost quantified: kv cache swap io dominates tail latency making memory pressure a tail-latency multiplier not just throughput cost — preemption is 60 percent of p99. Tail dominated. Memory pressure multiplier.
