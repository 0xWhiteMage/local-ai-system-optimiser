# Wave: entry 4747 (2026-12-26)

## 4747. ksm cpu consumption is dominated by page comparison at 28.8 percent and checksum computation at 26.1 percent making scan cost inherent to content-based deduplication rather than implementation overhead — measurement — https://doi.org/10.1145/3127479.3131616

- Grade: B+ (controlled measurement)
- Bucket: linux-memory. The ksm cost anatomy: over half of scan cpu is fundamental comparison and hashing work making deduplication cost scale with memory size regardless of optimization — cost intrinsic. memory-proportional. interference confirmed.
