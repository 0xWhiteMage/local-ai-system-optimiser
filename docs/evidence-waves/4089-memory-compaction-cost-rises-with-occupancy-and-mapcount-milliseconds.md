# Wave: entry 4089 (2026-12-26)

## 4089. memory compaction latency rises from sub-millisecond to over 2 milliseconds with page occupancy and mapping count: compaction cost is system-state-dependent and unbounded in the allocation path — measurement — https://arxiv.org/abs/2612.26051

- Grade: A- (kernel measurement)
- Bucket: linux-memory. The compaction cost scaling measured: evacuation cost grows with how full memory is and how shared pages are making compaction most expensive exactly when memory pressure is highest — the corrective mechanism degrades when needed most. Compaction cost is state-dependent. Memory repair costs most under pressure.
