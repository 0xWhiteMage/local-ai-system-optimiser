# Wave: entry 3001 (2026-12-26)

## 3001. strix halo mall cache re-read bandwidth reaches 719 gb/s within 32 mib falling off a cliff to dram speed at 48 mib: infinity cache behavior is size-thresholded — calibrated measurement — https://github.com/jaedync/crucible-strix-halo/blob/main/docs/CALIBRATION.md

- Grade: B+ (calibrated measurement)
- Bucket: amd. The cache-hierarchy discontinuity mapped: hot data within mall capacity runs 3x dram speed — model partitioning across the cache boundary changes effective bandwidth discontinuously. Kv cache or hot weight portions fitting in 32-48 mib operate in a different bandwidth regime than the rest. Memory hierarchy awareness is a decode optimization invisible to gross-bandwidth models.
