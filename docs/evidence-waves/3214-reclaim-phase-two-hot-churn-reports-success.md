# Wave: entry 3214 (2026-12-26)

## 3214. after cold pages are exhausted kernel reclaim evicts hot pages that fault back immediately: memory dot reclaim reports success while pure churn runs at 1.3-2.7x interval slowdown — measurement — https://arxiv.org/abs/2612.02176

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The reclaim-churn mechanism nailed with step-level records: the interface reports success for reclaiming memory that returns within milliseconds — success metrics are decoupled from outcomes. Explains why memory pressure response can look healthy in telemetry while application latency degrades: the kernel is recycling hot memory, not freeing cold memory. Reclaim effectiveness requires fault-back rate monitoring.
