# Wave: entry 4770 (2026-12-26)

## 4770. even in the best case a huge page consistently takes hundreds of microseconds to allocate due to zeroing and fallback can fail entirely wasting the compaction cost — measurement — https://www.usenix.org/system/files/atc22-mansi.pdf

- Grade: A- (peer-reviewed measurement, ATC)
- Bucket: linux-memory. The zeroing cost replication: hugepage allocation latency is structurally hundreds of microseconds making allocation-time zeroing the bottleneck independent of fragmentation — replicated. cost-model needed. validated.
