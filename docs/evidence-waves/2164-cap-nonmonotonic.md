# Wave: entry 2164 (2026-12-25)

## 2164. power cap latency benefit is non-monotonic: beyond the saturation point additional power raises energy without reducing latency — 200w optimal region versus 250w default — measurement — https://arxiv.org/html/2604.09611
- Grade: A- (controlled measurement)
- Bucket: gpu-power. The power-cap operating point mapped with the saturation mechanism visible: once the critical path is compute-or-bandwidth-saturated, extra power is pure waste. Caps above need don't just waste energy — latency slightly increases. There is a measured efficiency sweet spot per workload, and it's below the default. Direct evidence for power-cap tuning being beneficial at serving utilization — with the caveat the optimum is workload-specific.
