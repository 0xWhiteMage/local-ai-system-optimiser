# Wave: entry 4733 (2026-12-26)

## 4733. senpai production config reclaims at most 1 percent of workload memory every 6 seconds with psi threshold 0.1 percent because refault impacts are delayed needing measurement time making aggressive reclaim structurally wrong — production documentation — https://dl.acm.org/doi/10.1145/3746651

- Grade: A+ (production fleet documentation, Meta)
- Bucket: linux-memory. The gentle-reclaim specification exact: maximum 1% per 6 seconds chosen because refault damage is delayed making feedback-paced gentle reclaim the only safe production policy — 1% per 6s. delay-bounded. aggressive is harmful.
