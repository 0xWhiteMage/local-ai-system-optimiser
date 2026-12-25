# Wave: entry 2500 (2026-12-25)

## 2500. postgresql throughput up 30 percent latency down 24 percent across lts kernels: improvements are workload specific but consistent — longitudinal measurement — https://www.phoronix.com/review/linux-510-linux-74/2
- Grade: B+ (longitudinal measurement)
- Bucket: kernel. Multiple workload types improve across kernel generations but by different amounts: kernel upgrading is broadly positive but workload-shaped in magnitude. Some workloads regressed at specific versions (mariadb at 6.12) — kernel upgrading is not monotonically safe, which is why it's advisory not automated.
