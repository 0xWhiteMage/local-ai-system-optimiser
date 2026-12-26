# Wave: entry 4624 (2026-12-26)

## 4624. loading an inference model into a gpu increases idle power by 18w from 10w inactive idle to 28w active idle per gpu because loaded models disable idle power gating making model residency itself the power cost — measurement — https://www.cs.ucr.edu/~ajaha004/files/GPU-NEST.pdf

- Grade: B+ (controlled measurement)
- Bucket: gpu-power. The active-idle tax quantified: model residency costs 18w per gpu regardless of utilization making consolidation versus distribution an energy decision — 18w per resident model. Utilization-independent. Residency costs.
