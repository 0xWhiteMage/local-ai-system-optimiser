# Wave: entry 1248 (2026-12-24)

## 1248. driver version regression measured at 23x: nvidia 570 to 580 upgrade dropped rtx 5090 gguf inference from 115 to 5 tok/s — open-gpu-kernel-modules issue 1001 — https://github.com/NVIDIA/open-gpu-kernel-modules/issues/1001
- Grade: B (documented reproduction with ruled-out alternatives, open upstream)
- Bucket: driver-versions. Driver version is a first-order inference variable: a routine 570-to-580 upgrade collapsed RTX 5090 GGUF throughput 23x (115 to 5 tok/s) with CUDA mismatch, flash-attention version and code changes all ruled out. Driver upgrades are not inherently improvements — pinning and measuring before/after is the only safe practice.
