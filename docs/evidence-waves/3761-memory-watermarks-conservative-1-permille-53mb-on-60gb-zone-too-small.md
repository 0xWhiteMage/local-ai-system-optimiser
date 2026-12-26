# Wave: entry 3761 (2026-12-26)

## 3761. linux memory watermarks are conservatively set around 0.1 percent of zone capacity: 53-64mb on a 60gb zone too small to trigger timely reclaim before direct reclaim — measurement — https://arxiv.org/abs/2109.02922

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The watermark sizing gap documented: default watermarks assume workloads allocate in megabytes while modern services consume gigabytes — background reclaim starts too late so allocations hit direct reclaim. Watermark sizing is calibrated for a different era of memory consumption. Validates the watermark headroom target design.
