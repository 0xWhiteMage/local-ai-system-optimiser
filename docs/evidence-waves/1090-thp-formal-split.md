# Wave: entry 1090 (2026-12-24)

## 1090. formal THP analysis: redis -14.5 percent throughput and +492 percent p99 under always; OLAP scans +18.4 percent — IJCA — https://www.ijcaonline.org/archives/volume187/number131/chavali-ijca-2026-0d863fc2cc22.pdf
- Grade: A- (formal analysis with hardware performance counters, three trials, statistical tests)
- Bucket: thp-split. Redis under THP always lost 14.5% throughput with P99 latency up 492% and RSS up 49.7% from internal fragmentation, while OLAP scans gained 18.4% — the benefit/harm split is access-pattern determined, and madvise was statistically indistinguishable from never for random-access workloads. The strongest quantification yet of why always stays experimental.
