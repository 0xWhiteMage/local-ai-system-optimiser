# Wave: entry 2420 (2026-12-25)

## 2420. hotness unaware compressed swap wastes 15-30 percent cpu on mobile: size adaptive compression with hotness awareness reduces cpu significantly — measurement — https://arxiv.org/html/2502.12826v1
- Grade: B+ (measurement)
- Bucket: memory-management. The compression-cpu-cost evidence replicated on mobile: zram class systems pay meaningful cpu for compression of data that didn't need compressing. Hotness awareness is the missing piece — defaults compress indiscriminately. Inference model data is the worst case: high-entropy weights compress poorly, so the cpu cost buys almost nothing. Replication of the zram-compression-inversions evidence.
