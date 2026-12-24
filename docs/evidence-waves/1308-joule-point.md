# Wave: entry 1308 (2026-12-24)

## 1308. energy per inference is u-shaped in power cap: under-powering pays the fixed floor while over-powering pays superlinearly — the joule point — https://arxiv.org/pdf/2609.27926
- Grade: A (dense measured power-cap sweeps, eight levels per card, four GPUs, 20 models, released dataset)
- Bucket: power-capping. The energy-optimal power cap exists and is interior: energy per inference is U-shaped because power is superlinear in rate while the idle floor is paid regardless — under-powering pays the floor over longer runtime, over-powering pays the superlinear term. The optimum (Joule point) is workload-and-GPU specific but consistently below maximum cap — validating cap calibration as an efficiency primitive.
