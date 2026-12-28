# Wave: entry 9870 (2026-12-26)

## 9870. Mobile DNN-inference energy analysis: most DVFS studies focus on computing frequency while the impact of memory frequency on inference performance has been greatly overlooked — inference time depends jointly on compute and memory frequencies, and joint optimisation of both frequencies with communication resources yields near-optimal closed-form energy minimisation under deadline constraints. Single-knob frequency governance is structurally mismatched to memory-bound inference: the memory wall means memory frequency bounds achievable speedup regardless of compute frequency, so compute-only DVFS either wastes energy in memory-bound phases or misses savings available from memory scaling. Power governance must treat the frequency space as multi-dimensional — compute, memory, interconnect — because inference workloads move between dominance regimes within a single run. Evidence supports joint-control policies over independent per-domain governors. https://arxiv.org/abs/2608.13863

- Grade: A-
- Bucket: power-governance
