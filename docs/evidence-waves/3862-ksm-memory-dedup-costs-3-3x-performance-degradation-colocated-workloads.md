# Wave: entry 3862 (2026-12-26)

## 3862. kernel samepage merging increases cpu utilization 14-65 percent causing 3.3x performance degradation on colocated workloads: memory deduplication taxes the cpu it shares — measurement — https://www.usenix.org/system/files/atc25-ji.pdf

- Grade: A- (usenix measurement)
- Bucket: linux-memory. The ksm tradeoff quantified: memory savings from deduplication are paid in cpu contention and cache pollution — redis p99 latency degrades 3.7x on average because scanning competes with serving. Memory consolidation mechanisms have real costs that land on neighbors. Deduplication is not free capacity.
