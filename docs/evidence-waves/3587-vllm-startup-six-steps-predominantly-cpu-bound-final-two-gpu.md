# Wave: entry 3587 (2026-12-26)

## 3587. vllm startup decomposes into six steps of which four are cpu-bound and only the final two gpu-bound: the overall startup process is predominantly cpu-bounded before any weight loading dominates — measurement — https://proceedings.mlsys.org/paper_files/paper/2026/file/29416b66c2149872b9d1415a3fd2c5e0-Paper-Conference.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: serving. The startup-phase cpu-dominance replicated across 22 models: initialization compilation and memory planning consume more time than weight io — cpu provisioning determines availability more than storage speed. Confirms the cpu-bound cold start finding with full decomposition. Scaling fast cpus is a serving availability investment.
