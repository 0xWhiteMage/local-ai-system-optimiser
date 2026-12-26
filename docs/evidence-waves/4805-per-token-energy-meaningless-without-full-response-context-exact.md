# Wave: entry 4805 (2026-12-26)

## 4805. energy must be measured per whole generation response not per token because partial measurements ignore model and task characteristics making per-token comparisons systematically misleading — measurement — https://proceedings.neurips.cc/paper_files/paper/2025/file/9dc510e3d7b0b3b2a58ffed7a3ad6b0f-Paper-Datasets_and_Benchmarks_Track.pdf

- Grade: A- (peer-reviewed measurement, NeurIPS benchmark)
- Bucket: measurement. The energy granularity correction: per-token energy is undefined in batched serving because requests share iterations making only per-response accounting honest — token undefined. response-level required. methodological final.
