# Wave: entry 3559 (2026-12-26)

## 3559. the cuda context parking tax scales with the number of contexts adding approximately 52w per gpu on a 4xh100 node under tensor data and mixed parallelism: parallelism degree multiplies idle power — measurement — https://arxiv.org/abs/2605.23918v2

- Grade: A- (peer-reviewed measurement)
- Bucket: energy. The parking-tax scaling law quantified: idle cost is per-context not per-gpu so every parallelism degree multiplies the tax — tp4 pays 4x the context overhead of single-gpu. Parallelism choices carry an idle-energy dimension independent of serving performance. Replicates and extends the context-park findings to scaling structure.
