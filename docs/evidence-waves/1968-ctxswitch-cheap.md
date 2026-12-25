# Wave: entry 1968 (2026-12-25)

## 1968. direct context-switch cost is only 1.5 microseconds and 0.2 percent of compute time: the degradation mechanisms are indirect — cache destruction and scheduling artifacts, not the switch itself — controlled measurement — https://ranger.uta.edu/~jiang/publication/Conferences/2021/HPDC2021.pdf
- Grade: A- (controlled microbenchmark)
- Bucket: scheduler. Context-switch mythology corrected: the direct cost is negligible — the real costs are indirect (cache/btlb destruction, priority inversion artifacts, runqueue contention). Thread-count rules derived from switch-cost reasoning are measuring the wrong thing. Explains why oversubscription costs predictability rather than throughput (1894): variance comes from cache-state randomness, not switching overhead.
