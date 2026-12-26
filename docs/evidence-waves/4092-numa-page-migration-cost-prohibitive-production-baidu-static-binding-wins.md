# Wave: entry 4092 (2026-12-26)

## 4092. numa page migration requires a full cpu core to migrate 2gb making it prohibitive for online production: static numa binding outperforms autonuma at baidu — measurement — https://arxiv.org/html/2411.01460

- Grade: A (production measurement)
- Bucket: linux-memory. The migration cost reality documented at warehouse scale: thread lifetimes of 0.4-10ms are shorter than migration benefit horizons making autonuma actively harmful for typical cloud workloads — numa migration assumes stable long-running threads that dont exist. Migration cost exceeds migration benefit. Static binding beats dynamic correction.
