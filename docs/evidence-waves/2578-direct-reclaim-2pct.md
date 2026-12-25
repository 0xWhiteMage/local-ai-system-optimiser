# Wave: entry 2578 (2026-12-25)

## 2578. direct reclaim causes severe latency even at 0.8-2 percent of all reclaims: allocations wait for dirty page flushing, up to 1024 dirty pages flushed during a single allocation — android measurement atc — https://rausavar.github.io/pubs/liang_atc20.pdf
- Grade: A (peer-reviewed measurement)
- Bucket: memory-management. The direct reclaim cost quantified: even rare direct reclaim events dominate allocation latency because the allocating thread itself performs the dirty writeback. Memory pressure degrades latency nonlinearly and invisibly to average statistics. Validates the watermark-headroom design: keeping memory pressure below the direct-reclaim threshold is worth more than the memory it costs.
