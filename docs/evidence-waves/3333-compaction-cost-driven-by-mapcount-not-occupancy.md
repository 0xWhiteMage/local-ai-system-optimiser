# Wave: entry 3333 (2026-12-26)

## 3333. compaction evacuation cost varies 2x with page mapcount at fixed occupancy: unmapping dominates over copying — policies ranking by occupancy alone misorder candidates — measurement — https://arxiv.org/abs/2612.26051

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The compaction-cost structure measured: each additional mapping multiplies the unmapping work — shared pages are the expensive ones to move. Explains why compaction stalls are workload-dependent: cost depends on how memory is shared not just how full. Inference workloads with shared model mappings sit in the expensive-compaction regime.
