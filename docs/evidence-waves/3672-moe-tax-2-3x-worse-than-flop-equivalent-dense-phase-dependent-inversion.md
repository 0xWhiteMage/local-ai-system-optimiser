# Wave: entry 3672 (2026-12-26)

## 3672. moe models perform 2-3x worse than flop-equivalent dense models with load imbalance that harms prefill counterintuitively benefiting decode by activating fewer experts: the tax is phase-dependent — measurement — https://proceedings.mlsys.org/paper_files/paper/2026/file/42a452cbafa9dd64e9ba4aa95cc1ef21-Paper-Conference.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: inference-physics. The moe serving tax decomposed: the same routing distribution helps one phase and hurts the other so no single load-balancing objective serves both — prefill wants balance decode wants concentration. Flop equivalence does not imply serving equivalence. Architecture comparison requires per-phase analysis.
