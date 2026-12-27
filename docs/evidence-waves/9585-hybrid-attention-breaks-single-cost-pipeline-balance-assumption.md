# Wave: entry 9585 (2026-12-26)

## 9585. Parallelism analysis: sequence-pipeline methods balance chunk cost with a single function, but sparse, linear, and hybrid attention mechanisms introduce cost heterogeneity across operators, passes, and pipeline stages that breaks the single-function assumption — forward and backward cost peaks shift to different chunks, inflating the pipeline slot-duration bound even under nominally cost-balanced partitions. Scheduling conclusions validated on dense attention do not transfer to hybrid-architecture models, and heterogeneity-aware costing is required as architectures diversify. https://arxiv.org/abs/2612.40826

- Grade: B+
- Bucket: measurement-validity
