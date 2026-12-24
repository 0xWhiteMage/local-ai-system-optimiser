# Wave: entry 1413 (2026-12-24)

## 1413. tcp variant behavior diverges across workload types: throughput streaming distributed io and compute workloads each respond differently — controlled cloud evaluation — https://www.nature.com/articles/s41598-026-61100-w
- Grade: A (peer-reviewed controlled multi-workload comparison)
- Bucket: network-tuning. Workload-dependence of congestion control quantified: Cubic, Reno and BBR behave differently per workload class (streaming, distributed I/O, compute-intensive) — the algorithm that's best for bulk transfer is not best for interactive RPC. Serving systems mixing control-plane and data-plane traffic face a genuine multi-objective choice.
