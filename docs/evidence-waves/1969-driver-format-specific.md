# Wave: entry 1969 (2026-12-25)

## 1969. driver-version effects are model-format-specific: the rtx 5090 23x regression hit gguf while awq and fp16 were unaffected or improved — driver evaluation must be per-format — operator measurements — https://github.com/NVIDIA/open-gpu-kernel-modules/issues/1001
- Grade: A- (documented reproduction with ruling-out)
- Bucket: driver-runtime. The driver-upgrade advice refined: regressions are not uniform across workloads — the 580 regression was format-specific, invisible to operators running other quantization formats. Driver benchmarking must cover the formats actually served or the result does not transfer. Explains why driver-upgrade anecdotes conflict: everyone measures a different format mix. Validates the driver target's measured-before-committing design.
