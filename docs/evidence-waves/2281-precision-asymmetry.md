# Wave: entry 2281 (2026-12-25)

## 2281. strix halo backend asymmetry is precision-dependent: vulkan wins q4 decode 19-22 percent but rocm wins bf16 decode 117-121 percent — single missing driver capability — controlled measurement — https://doi.org/10.5281/zenodo.20404466
- Grade: A- (controlled same-commit measurement)
- Bucket: amd-inference. The backend question refined further: the winner depends on the precision, not just the workload phase. Rocm's bf16 advantage is 2.2x — massive — while vulkan's q4 advantage is modest. Backend choice is a three-way function of hardware, phase, and quantization. Another dimension of no-universal-configuration, with direct actionable reading: bf16 users must use rocm, q4 users can choose.
