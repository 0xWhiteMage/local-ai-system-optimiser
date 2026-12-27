# Wave: entry 9485 (2026-12-26)

## 9485. PyTorch compiler measurement on Apple M5: TorchInductor generates more kernels for dynamic shapes than for equivalent static shapes, increasing memory traffic and kernel-launch overhead — missed fusions arise from recorded shape equalities the compiler never consults and equalities holding only for some inputs; restoring shape-aware fusion decisions cuts Metal launches across all 26 rewrites with speedups up to 9.17×. Dynamic-shape workloads silently lose fusion benefits that static-shape benchmarks show. https://arxiv.org/abs/2612.35687

- Grade: B+
- Bucket: measurement-validity
