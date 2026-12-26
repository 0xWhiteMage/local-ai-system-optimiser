# Wave: entry 3251 (2026-12-26)

## 3251. nvidia driver 570 to 580 upgrade collapsed vllm gguf inference from 115 to 5 tokens per second on rtx 5090 — a 23x regression with no workload change — incident — https://github.com/NVIDIA/open-gpu-kernel-modules/issues/1001

- Grade: B (vendor-tracker incident)
- Bucket: drivers. The driver-version risk quantified at its extreme: a routine driver update can cost nearly all inference throughput with zero configuration change. Validates driver-change caution and version pinning for inference hosts: the driver is part of the measured system, not neutral infrastructure. Driver upgrades are inference-performance events requiring validation.
