# Wave: entry 1889 (2026-12-25)

## 1889. dirty writeback throttling is smooth but degrades writers proportionally: throttle begins at the midpoint between background and hard ratios — cawl cache-aware write model — https://arxiv.org/pdf/2306.05701
- Grade: A- (systematic analysis)
- Bucket: io-storage. The writeback throttle mechanism documented: dirtying processes slow smoothly rather than stalling hard once past the setpoint. For checkpoint-writing inference training or model downloads, the write rate is a function of the ratio configuration — dirty ratio tuning trades memory capacity for write burst smoothness. Replicated advice to lower ratios on fast nvme because the memory-relative defaults over-buffer on large-ram machines.
