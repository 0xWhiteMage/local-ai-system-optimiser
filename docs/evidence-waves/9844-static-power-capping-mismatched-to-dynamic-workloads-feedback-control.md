# Wave: entry 9844 (2026-12-26)

## 9844. Dynamic power regulation study for mixed HPC workloads: static power capping mechanisms such as Intel RAPL offer basic control but lack the flexibility to adapt to dynamically varying workloads, and feedback controllers scheduled by a memory-versus-compute phase indicator achieve lower tracking error, lower control variance, and smoother transients during phase changes — with the LPV design outperforming gain-scheduled PI. A fixed power cap is the wrong tool for a phased workload: memory-phase and compute-phase execution have different optimal power operating points, so a static cap is simultaneously too loose in one phase and too tight in the other. Power governance quality is a control-theoretic property, not a single number — evidence supporting dynamic governance mechanisms over fixed caps for variable workloads, while validating that caps remain the safe fallback when control infrastructure is absent. https://arxiv.org/abs/2608.03367

- Grade: A-
- Bucket: power-governance
