# Wave: entry 1086 (2026-12-24)

## 1086. PSI-guided zram ablation: delayed activation worse, bounded reclaim 6 percent better only for compute — arxiv 2608.13689 — https://arxiv.org/abs/2608.13689
- Grade: A- (controlled ablation, 180 confirmatory cases, pre-registered pilot)
- Bucket: swap-policy. Comparing static zram, PSI-delayed activation, and bounded cgroup reclaim across 9 VMs: delayed activation had higher p99 than both alternatives, and bounded reclaim helped compute p99 by 6% but was statistically indistinguishable for SQLite — memory-pressure policy benefit is workload-path dependent, validating read-only posture.
