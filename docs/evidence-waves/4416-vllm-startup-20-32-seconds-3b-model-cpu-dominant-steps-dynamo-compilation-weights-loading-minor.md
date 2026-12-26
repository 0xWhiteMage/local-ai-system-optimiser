# Wave: entry 4416 (2026-12-26)

## 4416. vllm startup takes 20.32 seconds for a 3b model with cpu-dominant steps like dynamo transformation 4.57s and platform detection 4.86s exceeding weight loading 0.92s — measurement — https://proceedings.mlsys.org/paper_files/paper/2026/file/29416b66c2149872b9d1415a3fd2c5e0-Paper-Conference.pdf

- Grade: A- (peer-reviewed measurement, MLSys)
- Bucket: serving. The cold start decomposition documented: most startup time is cpu-side compilation and initialization not weight loading making cold start a cpu problem not io — startup is cpu-bound. Weights are fast. Compilation dominates.
