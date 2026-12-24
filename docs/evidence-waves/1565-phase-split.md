# Wave: entry 1565 (2026-12-24)

## 1565. phase-split compilation doubles cpu serving throughput: prefill and decode need different execution plans and per-numa partitioning — sandwich evaluation — https://arxiv.org/html/2507.18454v1
- Grade: A- (systematic cross-platform evaluation)
- Bucket: cpu-inference. Prefill and decode are different workloads needing different compilation: phase-split execution plans with separate NUMA partitioning achieve 2.01x average throughput across five CPU platforms versus uniform execution. Validates the roofline evidence operationally: compute-bound prefill and memory-bound decode can't share one optimization strategy.
