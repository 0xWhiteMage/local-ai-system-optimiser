# Wave: entry 1354 (2026-12-24)

## 1354. gpu dvfs has four scalable variables with distinct effects: core frequency voltage memory frequency memory voltage — idle state p8 cannot run tasks — measurement study — https://arxiv.org/abs/1610.01784
- Grade: A- (systematic measurement study across 37 applications)
- Bucket: dvfs. GPU power anatomy: four independently scalable variables (fcore, Vcore, fmem, Vmem) with distinct performance-energy effects per application, and the P8 idle state that cannot execute work — memory-clock scaling is a first-order DVFS dimension separate from core scaling. The energy-optimal configuration is application-specific, corroborating the frequency-locking prohibition: fixed settings optimal for one workload are wrong for another.
