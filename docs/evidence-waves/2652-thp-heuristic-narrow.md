# Wave: entry 2652 (2026-12-25)

## 2652. thp numa interaction decreases hugepage success rate on standard page cache workloads: bail out strategy introduces kswapd dependency without helping locality — kernel developer measurement — https://lists.openwall.net/linux-kernel/2019/10/18/810
- Grade: B+ (kernel developer measurement)
- Bucket: memory-management. Mechanism level evidence the thp heuristics fail on ordinary workloads: the optimization case is narrow — heavily fragmented node with free memory while other nodes are not fragmented. Tuning heuristics optimized for rare configurations at the expense of common ones — validates skepticism of kernel memory automation on inference hosts.
