# Wave: entry 2829 (2026-12-26)

## 2829. zswap shrinker with iocost makes production workloads slower: writeback charged as debt stalls swapin and page cache reads — fixed series takes mysql from oom to 609 tps and cuts memory psi full 94 percent — production fleet measurement — https://lwn.net/Articles/1097010/

- Grade: A (production fleet measurement, kernel patch series)
- Bucket: linux-memory. The io-accounting interaction measured across a production fleet: zswap writeback issued as root io charges the victim cgroup as debt — the reclaim mechanism itself becomes the stall source. The fix moved writeback to per-lruvec kworkers and background priority: throughput doubled-plus and psi full dropped 94 percent. Memory-management correctness is an accounting-detail question — mechanisms interact in ways static configuration cannot anticipate.
