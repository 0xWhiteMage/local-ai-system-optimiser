# Wave: entry 9994 (2026-12-26)

## 9994. Analysis of GPU rendering workloads in 3D Gaussian Splatting on commodity hardware: the fundamental inefficiency is SM-level load imbalance — uneven tile workloads create a long execution tail leaving most streaming multiprocessors idle while a few process computationally intensive tiles, worst in large-scale scenes. Software-defined scheduling alone — a persistent kernel scheduling heavy tiles first and selectively chunking outlier tiles across multiple thread blocks, with a per-frame policy driven by statistics already in the pipeline — accelerates alpha blending up to 2.93x averaged per scene and up to 5.6x on the most imbalanced frames, with no retraining, no algorithmic change, and no specialized hardware. GPU utilization losses from work distribution can exceed everything algorithmic optimization recovers: the idle silicon is invisible in kernel-level profiling because every kernel is busy — the imbalance lives BETWEEN tiles, not within kernels. Scheduling is a first-order performance lever orthogonal to computation optimization. https://arxiv.org/abs/2611.12319

- Grade: A-
- Bucket: memory-hierarchy
