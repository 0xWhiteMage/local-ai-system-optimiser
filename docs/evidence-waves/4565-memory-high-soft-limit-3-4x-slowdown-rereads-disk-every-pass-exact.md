# Wave: entry 4565 (2026-12-26)

## 4565. at the memory.high soft limit a workload reading a 1gb file repeatedly becomes 3.4 times slower because it must re-read from disk in every pass making soft memory limits a hidden throughput tax — measurement — https://arxiv.org/abs/2612.33685

- Grade: B+ (controlled measurement)
- Bucket: linux-memory. The memory.high throttle quantified: soft limits cause eviction-refault loops costing 3.4x throughput without any kill event — invisible degradation unlike the oom killer — memory.high costs 3.4x. Silent throttle. No kill signal.
