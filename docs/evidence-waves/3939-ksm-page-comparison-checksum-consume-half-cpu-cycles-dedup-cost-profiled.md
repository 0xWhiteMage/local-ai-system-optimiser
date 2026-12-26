# Wave: entry 3939 (2026-12-26)

## 3939. ksm profiling shows page comparison and checksum consume 28.8 and 26.1 percent of cpu cycles respectively: memory deduplication is compute-expensive by mechanism — measurement — https://doi.org/10.1145/3127479.3131616

- Grade: B+ (controlled measurement)
- Bucket: linux-memory. The ksm cost decomposition: deduplication requires scanning and comparing memory continuously making memory savings a cpu-for-capacity trade — the scanning cost scales with memory size regardless of hit rate. Ksm economics are workload-and-scale-dependent. Confirms ksm negative posture.
