# Wave: entry 1141 (2026-12-24)

## 1141. cpu isolation for hpc: mean throughput near-neutral, gains in tail reduction; requires kernel recompile and housekeeping cores — HPC kernel-tuning study — https://hps.vi4io.org/_media/teaching/summer_term_2025/stud/nthpda/salaheldin_soliman.pdf
- Grade: B+ (controlled experiments with anomaly documentation across VM/bare-metal)
- Bucket: cpu-isolation. nohz_full/isolcpus/rcu_nocbs isolation: long compute-bound phases stay near-neutral on mean throughput; the measurable win is tightened p95/p99.9 tails. Requires CONFIG_NO_HZ_FULL kernels (absent from stock distro kernels), at least one housekeeping core per NUMA node, and explicit SMT/NUMA placement — the complexity budget explains why isolation is rare outside HPC and validates no-automation for general inference machines.
