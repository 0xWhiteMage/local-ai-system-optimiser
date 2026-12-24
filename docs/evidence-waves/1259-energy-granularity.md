# Wave: entry 1259 (2026-12-24)

## 1259. energy measurement granularity matters: per-response not per-token because verbosity differs across models — ml.energy methodology — https://proceedings.neurips.cc/paper_files/paper/2025/file/9dc510e3d7b0b3b2a58ffed7a3ad6b0f-Paper-Datasets_and_Benchmarks_Track.pdf
- Grade: A (peer-reviewed benchmark methodology, production serving stack)
- Bucket: measurement-methodology. Energy-per-token comparisons are confounded by verbosity: models producing longer answers for the same prompt show worse per-token energy despite identical efficiency. The response is the correct granularity for real-world-representative measurement — steady-state serving conditions, production-grade stacks, fixed-size datasets mimicking long-term deployment.
