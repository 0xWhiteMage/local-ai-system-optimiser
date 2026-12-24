# Wave: entry 1112 (2026-12-24)

## 1112. mxfp4 lossless serving +31.7 percent prefill +30.2 percent decode over fp8 baseline on m5 ultra — mlx-serve PR 1256 — https://github.com/ddalcu/mlx-serve/pull/1256
- Grade: B+ (controlled A/B methodology with exactness classes, repeated seeds, fresh-server runs)
- Bucket: quantization-format. DeepSeek-V4.1 served on M5 Ultra: MXFP4 lossless conversion gained 31.7% prefill and 30.2% decode over the FP8 starting stack, lossy up to +47.2% — quantization format conversion is a first-order throughput variable on Apple Silicon. The switch-class discipline (EXACT/REORDER/DRAFT-ONLY/LOSSY) is exemplary measurement hygiene worth emulating.
