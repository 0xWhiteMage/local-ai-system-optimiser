# Wave: entry 3417 (2026-12-26)

## 3417. hugepage benefit ranges from 0.25 percent in mongodb to 7 percent in canneal and one workload sees net regression because compaction overhead exceeds the region-level gains — measurement — https://www.usenix.org/system/files/atc22-mansi.pdf

- Grade: A (peer-reviewed measurement)
- Bucket: linux-memory. The thp benefit variance quantified across datacenter workloads: 28-fold spread in benefit magnitude with sign reversal when system costs are included — the workload-level win becomes a system-level loss. Runtime improvement loosely correlated with page walk cycles. Confirms thp as correctly experimental: even the positive case is small and fragile.
