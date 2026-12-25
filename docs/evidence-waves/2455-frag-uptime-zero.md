# Wave: entry 2455 (2026-12-25)

## 2455. memory fragmentation uncorrelated with server uptime: pearson 0.003 — servers fragment within the first hour — meta fleet measurement — https://dl.acm.org/doi/pdf/10.1145/3579371.3589079
- Grade: A (fleet-scale measurement)
- Bucket: memory-management. The uptime-fragmentation myth formally refuted at fleet scale: fragmentation is workload-created in the first hour, then static — restarting doesn't meaningfully reset it because workloads re-fragment immediately. Fragmentation management must be continuous or preventative, not periodic. Replication and extension of the earlier meta-scan evidence with the correlation analysis.
