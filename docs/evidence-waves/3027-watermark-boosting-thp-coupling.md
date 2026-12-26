# Wave: entry 3027 (2026-12-26)

## 3027. watermark boosting primarily helps thp allocation latency and is disabled by default when thp is off: the anti-fragmentation machinery exists mostly for hugepages — kernel patch documentation — https://lore-kernel.gnuweeb.org/linux-mm/20200225141534.5044-4-mgorman@techsingularity.net/t/

- Grade: A (kernel patch documentation)
- Bucket: linux-memory. The thp-compaction-boosting coupling documented: much of the kernel proactive memory machinery exists to serve hugepage allocation — hosts not using thp pay reclaim costs for a benefit they never receive. The experimental tiering of thp propagates: no thp means the watermark machinery is pure overhead. Memory subsystem costs cascade from feature interactions.
