# Wave: entry 1422 (2026-12-24)

## 1422. swap readahead wastes 45 percent of io on anonymous memory versus under 7 percent on file-backed: the heuristic mismatch measured — kernel analysis — https://lpc.events/event/20/contributions/2421/attachments/2116/4689/Better%20Anon%20(Swap)%20Readahead%20(2).pdf
- Grade: B+ (kernel-conference measurement analysis)
- Bucket: swap. Readahead effectiveness is access-pattern-dependent, measured: anonymous swap readahead hits only 55% (45% wasted IO) while file readahead hits over 93% — the same heuristic succeeds or fails depending on workload locality. Random-access workloads make readahead actively harmful: wasted IO amplifies both latency and memory pressure.
