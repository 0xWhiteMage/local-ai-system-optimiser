# Wave: entry 3842 (2026-12-26)

## 3842. vllm cold start decomposes into six steps that are all cpu-bound except kv profiling and cuda graph capture: initialization is predominantly host-limited not gpu-limited — measurement — https://proceedings.mlsys.org/paper_files/paper/2026/file/29416b66c2149872b9d1415a3fd2c5e0-Paper-Conference.pdf

- Grade: A (mlsys systematic study)
- Bucket: serving. The cold-start composition confirmed systematically across 22 models: startup is a cpu problem making faster storage or gpu upgrades ineffective for scaling lag — production engine initialization alone ranges 1-15 minutes mean and up to 40 minutes p95. Autoscaling responsiveness is structurally bounded. Cold start is a systems problem not a hardware problem.
