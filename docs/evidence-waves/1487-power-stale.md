# Wave: entry 1487 (2026-12-24)

## 1487. nvidia-smi power readings update at only 10-50hz with 20-101ms periods: sampling below 100ms returns mostly repeated stale values — measurement-frequency analysis — https://arxiv.org/html/2312.02741v3
- Grade: A (controlled measurement analysis)
- Bucket: measurement. The power-monitoring blind spot quantified: nvidia-smi power readings hold constant for 20ms (V100) to 101ms (A100) regardless of query rate — sampling faster than the update period just rereads stale values, and GPU activity at GHz timescales is invisible in 10-50Hz data. Power measurements of sub-100ms events are fiction: corroborates the bench's coarse-sampling design with mechanism detail.
