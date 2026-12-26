# Wave: entry 4867 (2026-12-26)

## 4867. reducing gpu frequency from 2842 to 180 mhz achieves 42 percent energy savings with only 1-6 percent latency increase because decode dominates 77-91 percent of inference time and is frequency-insensitive — measurement — https://arxiv.org/abs/2501.08219

- Grade: B+ (controlled measurement, 5 models 1B-32B)
- Bucket: linux-power. The clock-ceiling replication extends: decode frequency insensitivity now measured across a 16x frequency range on five model sizes making the effect robust — replicated again. extreme range. strong positive class for decode-dominated.
