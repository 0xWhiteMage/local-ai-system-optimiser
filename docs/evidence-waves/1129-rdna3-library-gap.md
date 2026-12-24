# Wave: entry 1129 (2026-12-24)

## 1129. rdna3 w4a4 kernel patch 7.4-9.2x over shipped comfyui; hipblaslt +15-50 percent over default rocblas — svdquant-rocm benchmarks — https://github.com/thefahien/svdquant-rocm
- Grade: B+ (benchmarked with published logs, hardware-roofline referenced)
- Bucket: backend-choice. On gfx1100: the shipped W4A4 path runs at 4-7x below BF16 while the patched kernel reaches 50-56% of the 246 TOPS INT4 peak; PyTorch defaults to rocBLAS at 53-72 TFLOPS where hipBLASLt adds 15-50% and TunableOp reaches 88-92 — library defaults are far from hardware capability on RDNA3, and engine/build configuration dominates any OS-level tuning headroom.
