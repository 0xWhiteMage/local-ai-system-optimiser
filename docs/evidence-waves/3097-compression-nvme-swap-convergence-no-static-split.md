# Wave: entry 3097 (2026-12-26)

## 3097. nvme swap and compression swap now perform comparably: no static division of labor between them wins across resource conditions — measurement — https://2025.eurosys.org/posters/final/eurosys25posters-final108.pdf

- Grade: B+ (controlled measurement)
- Bucket: linux-memory. The swap-tier convergence documented: as devices got faster the compression advantage narrowed to workload-dependence — the zram-always-wins finding is conditionally true, cpu-availability-dependent. Under cpu contention nvme can win; under io contention compression wins. Another replication: even the swap backend choice is state-dependent, validating read-only advisory posture.
