# Wave: entry 3879 (2026-12-26)

## 3879. over-ballooning crashes guest workloads outright: memory overcommit techniques hit cliffs where the workload dies rather than degrading — measurement — https://dl.acm.org/doi/pdf/10.1145/2541940.2541969

- Grade: B+ (controlled measurement)
- Bucket: linux-memory. The memory-overcommit cliff documented: ballooning and similar techniques work until they suddenly do not — degradation is not gradual but catastrophic at the working-set boundary. Memory reclamation has a hard floor at the working set size. Headroom estimation error is unforgiving.
