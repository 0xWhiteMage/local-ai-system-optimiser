# Wave: entry 9690 (2026-12-26)

## 9690. Stage- and function-level profiling of two standard RGB-D SLAM systems on identical Raspberry Pi 5 hardware and sequences: RTAB-Map costs 150-462 ms per frame full-pipeline versus 26-62 ms for ORB-SLAM3 — a 5-7x gap dominated by optimizing a pose graph that keeps growing because working memory is unbounded by default. Edge-system cost is dominated by unbounded state accumulation design choices, not by compute demand of the task: identical workloads differ by an order of magnitude depending on whether the algorithm bounds its own memory, and default configurations hide the true cost structure. https://arxiv.org/abs/2611.16472

- Grade: A-
- Bucket: memory-hierarchy
