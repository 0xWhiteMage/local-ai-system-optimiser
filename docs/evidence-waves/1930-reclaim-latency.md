# Wave: entry 1930 (2026-12-25)

## 1930. memory reclaim degrades latency-critical services even when they have enough memory: priority reclaim reduces p99 latency 92 percent and improves throughput 4.75x — pmr measurement — https://doi.org/10.1109/icpads60453.2023.00327
- Grade: A- (controlled measurement)
- Bucket: memory-management. Reclaim is a system-wide latency event, not a per-process one: lc services degrade from reclaim caused by co-located workloads even with adequate their-own memory. The watermark/reclaim configuration is a latency-protection mechanism for everything on the host, not just the allocating process — more evidence that memory headroom management is a serving-latency variable, validating the watermark target's motivation from the latency side.
