# Wave: entry 1564 (2026-12-24)

## 1564. optimized arm cpu kernels beat llama.cpp 3.15x at 8 threads — but gains vanish at 64 cores where decode is purely memory-bound — graviton kernel measurement — https://arxiv.org/abs/2501.00032
- Grade: A- (controlled kernel-level measurement)
- Bucket: cpu-inference. Kernel quality matters until bandwidth saturates: optimized Arm GEMV kernels beat reference implementations 3.15x at low thread counts but provide no improvement at 64 cores because batch-1 decode is purely memory-bound there. Compute optimization has a bandwidth ceiling: below it kernel quality dominates, above it memory does — thread count is the crossover dial.
