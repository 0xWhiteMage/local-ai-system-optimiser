# Wave: entry 3610 (2026-12-26)

## 3610. l2 bandwidth scales proportionally with sm clock on b200 but sub-proportionally at slopes 0.44-0.58 on other gpus: the clock-bandwidth relationship is device-specific not architectural — measurement — https://arxiv.org/abs/2612.19167

- Grade: B+ (controlled measurement)
- Bucket: energy. The frequency-scaling heterogeneity documented at hardware level: identical bandwidth-probing kernels produce opposite scaling laws across gpu generations — power management conclusions cannot transfer across devices. Bytes-per-cycle is not constant making frequency tradeoffs device-specific. Clock optimization requires per-device measurement.
