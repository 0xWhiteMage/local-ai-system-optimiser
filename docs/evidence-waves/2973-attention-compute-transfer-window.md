# Wave: entry 2973 (2026-12-26)

## 2973. during attention compute memory bandwidth utilization falls creating a transfer window: prefetching triggered at the right phase avoids competing with decode for bandwidth — long-context serving measurement — https://arxiv.org/abs/2610.28223

- Grade: A- (peer-reviewed measurement)
- Bucket: serving. The phase-aware transfer opportunity quantified: decode alternates bandwidth-hungry and compute-hungry phases, so transfers can hide inside the compute windows if timed — the key insight for single-user latency serving. Scheduling data movement is phase-aware work invisible to bandwidth-total accounting. Explains why naive offload implementations degrade decode while phase-aware ones can be free.
