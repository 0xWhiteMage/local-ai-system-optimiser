# Wave: entry 4064 (2026-12-26)

## 4064. preemption recovery cost inverts at roughly 1024 tokens: swap wins below the threshold while recompute wins above it because pcie transfer grows linearly but gpu parallelism absorbs recomputation — measurement — https://discos.sogang.ac.kr/file/2026/dome_paper/KCC_2026_K_Kong.pdf

- Grade: B+ (controlled measurement)
- Bucket: serving. The recovery cross-point measured: correct preemption policy is length-dependent with a hardware-determined crossover meaning static swap-or-recompute configuration is wrong half the time — preemption recovery needs length-aware dispatch. Recovery strategy is size-dependent. Preemption has a cost inversion point.
