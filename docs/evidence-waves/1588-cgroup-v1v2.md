# Wave: entry 1588 (2026-12-24)

## 1588. cgroup v1 tail latencies exceed v2 for identical isolation: the accounting implementation itself differs 2.4 percent in instruction count — nfv measurement — https://doi.org/10.1109/nfv-sdn59219.2023.10329612
- Grade: A- (peer-reviewed measurement)
- Bucket: cgroups. Even the cgroup VERSION matters for latency: v1 and v2 provide identical isolation but v1's tail latencies measure higher, traceable to instruction-count differences in the accounting hot path. Latency-sensitive inference in containers should verify the host cgroup version — it is a kernel-deployment variable, not an application property.
