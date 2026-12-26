# Wave: entry 4192 (2026-12-26)

## 4192. vllm cold start decomposition shows get model info 4.86s and dynamo transformation 4.57s dominate while loading weights takes only 0.92s: startup is cpu-compilation-bound not weight-transfer-bound — measurement — https://proceedings.mlsys.org/paper_files/paper/2026/file/29416b66c2149872b9d1415a3fd2c5e0-Paper-Conference.pdf

- Grade: A (peer-reviewed measurement)
- Bucket: serving. The cold start decomposition quantified: weight loading is a small fraction of startup time making faster storage ineffective for reducing cold start — initialization is compilation-dominated. Weights are fast. Compilation is slow. Cpu is the bottleneck.
