# Wave: entry 2862 (2026-12-26)

## 2862. gpu dvfs survey: 24 kernels suffer over 30 percent energy increase when memory frequency scales down 30 percent because execution time increases significantly — frequency scaling effects kernel-dependent — measurement survey — https://arxiv.org/pdf/1610.01784

- Grade: B+ (measurement survey)
- Bucket: power-energy. The memory-clock-energy trap documented a decade ago: lowering memory clocks can increase total energy because the workload runs longer — energy is power times time, and memory-bound kernels stretch time exactly when memory slows. The memory-clock-locking prohibition validated from the energy side: clock reduction is not energy reduction when work is memory-bound.
