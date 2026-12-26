# Wave: entry 2723 (2026-12-26)

## 2723. hotness fragmentation limits linux proactive reclaim: a single frequently used object keeps an entire page resident with the cold bytes around it — object placement determines reclaimability — experimental study — https://arxiv.org/abs/2612.02176

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The granularity wall of memory reclaim measured: reclamation operates on pages, but object hotness is sub-page — one hot object pins all the cold bytes sharing its page. Proactive reclaim (cgroup memory.reclaim, zswap writeback) hits a floor set by object placement, not policy. Another structural limit on memory tuning: the kernel cannot reclaim what allocation geometry pins, and geometry is application-owned.
