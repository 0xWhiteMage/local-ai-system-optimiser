# Wave: entry 3543 (2026-12-26)

## 3543. cgroups v2 achieves the same isolation as v1 with 2.4 percent fewer instructions and lower tail latencies: the newer memory-controller implementation is strictly more efficient for latency-critical containers — measurement — https://www.net.in.tum.de/fileadmin/TUM/NET/NET-2023-11-1/NET-2023-11-1_03.pdf

- Grade: B+ (controlled measurement)
- Bucket: linux-memory. The cgroup version comparison measured in isolation: v2 is a rare case where the newer mechanism is uniformly better — the tail-latency improvement comes from implementation efficiency not policy. Container runtime version selection affects latency at percent scale even with identical configuration.
