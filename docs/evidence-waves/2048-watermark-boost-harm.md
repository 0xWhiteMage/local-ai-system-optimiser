# Wave: entry 2048 (2026-12-25)

## 2048. facebook disables watermark boosting fleet-wide: premature kswapd wakeups cause reclaim bursts and refault stalls while memory is free — kernel patch evidence — https://lore.kernel.org/lkml/20201020175833.397286-1-hannes@cmpxchg.org/
- Grade: A (kernel patch from major operator with production motivation)
- Bucket: memory-reclaim. Meta's watermark evidence sharpened: the boosting mechanism itself causes harm — kswapd wakes on one full node while others are empty, producing reclaim bursts and cache refault stalls with plenty of memory free. Their fleet reasoning is explicit: throughput scales with available memory, utilization trumps fragmentation-trend concerns. A kernel tunable with production-operator evidence of harm at the default — but the correct value depends on whether fragmentation or utilization binds, which is machine-and-workload-dependent.
