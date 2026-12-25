# Wave: entry 1917 (2026-12-25)

## 1917. postgresql and clickhouse gains from kernel upgrades come with lower latency as well as throughput: postgres 30 percent throughput at 76 percent of the latency 5.10 to 7.4 — same longitudinal benchmark — https://www.phoronix.com/review/linux-510-linux-74/2
- Grade: B+ (large benchmark matrix)
- Bucket: kernel-version. Latency and throughput both improve across kernel versions — the win is not a tradeoff but a systematic improvement, unusual in this evidence base. Worth noting as the rare free-lunch finding: kernel upgrades are close to strictly dominant for server workloads, modulo workload-specific regressions like 1915's mariadb case.
