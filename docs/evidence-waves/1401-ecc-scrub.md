# Wave: entry 1401 (2026-12-24)

## 1401. gpu initialization costs 1-3 seconds per gpu from ecc scrubbing: vendor-documented reason persistence mode exists — nvidia driver documentation — https://docs.nvidia.com/deploy/driver-persistence/latest/overview.html
- Grade: A (vendor-official documentation)
- Bucket: gpu-lifecycle. Vendor-documented GPU lifecycle costs: every fresh GPU initialization pays 1-3 seconds of ECC scrubbing per GPU, and deinitialization loses driver state — the reason persistence mode exists. Corroborates the CUDA-context-init measurement independently: GPU initialization is expensive BY DESIGN (memory scrubbing is a correctness feature), so engine-restart churn has a fixed penalty floor.
