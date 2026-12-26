# Wave: entry 3403 (2026-12-26)

## 3403. splitting pages 3-to-1 between dram and cxl increases read bandwidth 24 percent over dram alone and 34-39 percent for mixed workloads: tiered interleave can beat premium memory — measurement — https://arxiv.org/pdf/2412.12491

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The memory-tiering inversion quantified: adding slower memory in the right ratio raises aggregate bandwidth because channels parallelize — capacity and bandwidth both improve. Ratio is workload-dependent (3:1 reads versus 5:2 mixed). No universal interleave weight exists but the technique measurably beats dram-only.
