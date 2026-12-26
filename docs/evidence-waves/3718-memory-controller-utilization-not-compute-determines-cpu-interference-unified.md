# Wave: entry 3718 (2026-12-26)

## 3718. gpu compute utilization at 76.3 percent raises cpu task latency only 0.8 percent while memory controller utilization at 64.3 percent causes near-100 percent deadline misses: memory bandwidth is the interference channel — measurement — https://dl.acm.org/doi/pdf/10.1145/3838177.3841726

- Grade: B+ (controlled measurement)
- Bucket: inference-physics. The interference-channel identification on unified memory: compute and memory utilization are independent so monitoring compute misses the mechanism entirely — memory controller saturation is invisible in standard gpu metrics. Robotics deadlines missed while gpu looked fine. System quietness protects memory bandwidth not compute.
