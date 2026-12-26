# Wave: entry 3371 (2026-12-26)

## 3371. decode shows dram read bandwidth utilization near 80 percent frequently peaking 100 while tensor core activity averages under 30 and sm issue under 10: the binding constraint is memory — measurement — https://arxiv.org/html/2607.29575

- Grade: A- (peer-reviewed measurement)
- Bucket: gpu-compute. The decode bottleneck hierarchy replicated with counters: compute units idle while memory saturates — increasing batch cannot help past the bandwidth wall. Hardware-level confirmation that decode throughput is a memory system property. Matches the earlier dcgm evidence across independent measurement infrastructure.
