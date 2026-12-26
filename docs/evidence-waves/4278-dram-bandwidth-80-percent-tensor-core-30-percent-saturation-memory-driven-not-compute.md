# Wave: entry 4278 (2026-12-26)

## 4278. dram read bandwidth utilization stays close to 80 percent with peaks near 100 while tensor core activity stays below 30 percent: throughput saturation is memory-bandwidth-driven not compute-limited — measurement — https://arxiv.org/html/2607.29575

- Grade: A- (controlled measurement)
- Bucket: serving. The saturation driver confirmed: memory bandwidth saturates while compute idles making throughput limits memory-determined not compute-determined — memory is the ceiling. Compute is idle. Bandwidth is saturated.
