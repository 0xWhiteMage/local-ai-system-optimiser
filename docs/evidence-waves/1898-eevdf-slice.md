# Wave: entry 1898 (2026-12-25)

## 1898. eevdf base slice tuning moves input latency 168 to 104ms versus cfs baseline: scheduler tunables are first-order latency variables, not micro-optimizations — kernel measurement — https://lists.openwall.net/linux-kernel/2023/10/02/857
- Grade: B+ (kernel-developer measurement, specific workload)
- Bucket: scheduler. The default scheduler's internal parameters move latency 40%+ on interactive workloads — but the direction depends on the workload and core count (the improvement came from disabling eligibility on a 2-core system). Scheduler tunables are powerful and workload-specific, exactly the profile that must stay experimental rather than default. Kernel version itself is a latency variable: 6.6+ eevdf improves tails but regresses some medians.
