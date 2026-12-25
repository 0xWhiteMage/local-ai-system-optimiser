# Wave: entry 1773 (2026-12-25)

## 1773. batch-1 decode uses 1.56 percent of tensor-core rows: gmma instructions pad to fixed m64 fragments, so utilization counters charge zero-padded work — measured compute utilization of 9.5 percent is really 0.11 percent useful — hopper dissection — https://arxiv.org/abs/2609.12923
- Grade: A (hardware-counter-rooted analysis)
- Bucket: measurement-methodology. GPU utilization metrics are structurally misleading at small batch: the hardware cannot issue partial fragments, so counters cannot distinguish useful work from padding. compute_sol_pct interpretation fails by 86x at batch 1. Dashboard-driven optimization is steering on numbers that mean something different than assumed — the tensor-cores-idle finding now has the mechanism, and it is architectural, not schedulable-away.
