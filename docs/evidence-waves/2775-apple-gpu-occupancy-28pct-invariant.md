# Wave: entry 2775 (2026-12-26)

## 2775. apple silicon gpu occupancy stays at 28 percent regardless of speculative decoding configuration: arithmetic units largely idle across all k values — xcode instruments measurement — https://arxiv.org/abs/2604.16368

- Grade: B+ (measurement)
- Bucket: apple-memory. The utilization-floor replication on apple: decode leaves arithmetic units 72 percent idle regardless of configuration — the same structural finding as tensor-cores-88-percent-idle on nvidia. Speculative decoding cannot fix occupancy because the bottleneck is memory, not compute scheduling. Hardware utilization dashboards showing high utilization during decode measure memory-controller activity, not compute.
