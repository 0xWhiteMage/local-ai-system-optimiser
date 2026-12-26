# Wave: entry 4043 (2026-12-26)

## 4043. nvidia-smi utilization measures kernel-active time fraction not resource utilization: a kernel occupying one percent of gpu resources reads as fully utilized — measurement — https://arxiv.org/html/2501.16909v2

- Grade: A- (controlled measurement)
- Bucket: measurement. The utilization metric semantics documented: the most-watched gpu metric measures activity not exploitation making utilization readings structurally uninformative about capacity headroom — utilization is a binary-ish signal not a continuous one. Gpu monitoring is semantically broken. Capacity inference needs pipe-level metrics.
