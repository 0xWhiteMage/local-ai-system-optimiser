# Wave: entry 3666 (2026-12-26)

## 3666. zswap with manually tuned parameters achieves only 15 percent cold memory coverage while ml autotuning reaches 20 percent: static configuration captures only part of the available benefit fleet-wide — measurement — https://dl.acm.org/doi/pdf/10.1145/3297858.3304053

- Grade: A+ (production fleet measurement)
- Bucket: linux-memory. The static-config deficit measured at google scale: even vendor-tuned static parameters underperform adaptive tuning because workload mix shifts — compression effectiveness is workload-state-dependent at fleet level. 4-5 percent dram tco reduction with zero performance sli difference. Validates feedback-over-static posture.
