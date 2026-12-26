# Wave: entry 4662 (2026-12-26)

## 4662. mixture of experts models perform 2-3x worse than flop-equivalent dense models at serving with the tax varying by phase and parallelism and load imbalance counterintuitively benefiting decode by activating fewer experts — measurement — https://proceedings.mlsys.org/paper_files/paper/2026/file/42a452cbafa9dd64e9ba4aa95cc1ef21-Paper-Conference.pdf

- Grade: A (peer-reviewed measurement, MLSys)
- Bucket: gpu. The moe tax quantified: sparse activation saves training compute but costs serving 2-3x versus dense at equal inference flops making moe a training-inference tradeoff — 2-3x serving tax. phase-dependent. not free capacity.
