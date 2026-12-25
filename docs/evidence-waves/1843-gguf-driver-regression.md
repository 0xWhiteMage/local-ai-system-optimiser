# Wave: entry 1843 (2026-12-25)

## 1843. rtx 5090 gguf inference regression 23x after driver 570 to 580 upgrade: 115 to 5 tok/s, cuda mismatch ruled out, non-gguf models unaffected — nvidia issue tracker — https://github.com/NVIDIA/open-gpu-kernel-modules/issues/1001
- Grade: B+ (documented reproduction, vendor tracker)
- Bucket: driver-version. Driver upgrades are format-specific regression risks: the same driver improved or left unchanged non-gguf paths while destroying gguf throughput 23x. Driver version is a first-order inference variable in BOTH directions — the cuda-graph fix needs 590+ on gb10 while this regression came FROM upgrading. No universal answer: pin drivers deliberately, test per workload format, upgrade with evidence.
