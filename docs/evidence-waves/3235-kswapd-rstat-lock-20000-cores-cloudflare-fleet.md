# Wave: entry 3235 (2026-12-26)

## 3235. cloudflare measured 20000 cpu cores fleet-wide spinning on the cgroup rstat lock inside kswapd: wake-all-kswapds triggers self-inflicted contention on multi-numa hosts — production measurement — https://lists.openwall.net/linux-kernel/2024/06/17/1285

- Grade: A- (production fleet measurement)
- Bucket: linux-memory. The memory-management self-interference quantified at fleet scale: the kernel's own reclaim path burns more cpu than many workloads — memory pressure response is itself a performance hazard. Reclaim cost is not proportional to memory freed; it is lock-contention-shaped and grows with numa nodes. Another mechanism behind memory-pressure latency spikes invisible to application metrics.
