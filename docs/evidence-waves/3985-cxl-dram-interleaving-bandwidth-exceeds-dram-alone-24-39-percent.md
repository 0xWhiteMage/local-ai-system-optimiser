# Wave: entry 3985 (2026-12-26)

## 3985. tiered dram plus cxl interleaving exceeds pure dram bandwidth by 24-39 percent at optimal ratios: heterogeneous memory can add rather than subtract bandwidth when interleaved correctly — measurement — https://arxiv.org/pdf/2412.12491

- Grade: B+ (controlled measurement)
- Bucket: linux-memory. The tiered-memory inversion documented: adding slower memory increases aggregate bandwidth because channels parallelize — tiering is not purely a latency trade but can be a bandwidth win. Memory expansion economics are ratio-dependent. The optimal interleave ratio is workload-read-write-specific.
