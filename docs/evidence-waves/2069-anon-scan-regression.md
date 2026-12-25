# Wave: entry 2069 (2026-12-25)

## 2069. kernel anon-reclaim improvements caused 2 percent production webserver regression: scan cost rose because rotated mmapped pages are expensive — kernel analysis — https://lists.openwall.net/linux-kernel/2022/10/13/1266
- Grade: A- (kernel developer production analysis)
- Bucket: memory-reclaim. Even correct-direction kernel improvements produce regressions: making anonymous reclaim cheaper increased scanning cost on mmapped-heavy workloads. Reclaim is a zero-sum cpu-for-memory trade at the margin — kernel version changes move the balance in both directions. More evidence that kernel version itself is a performance variable beyond user control.
