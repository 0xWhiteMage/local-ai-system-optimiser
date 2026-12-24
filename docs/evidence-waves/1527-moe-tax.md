# Wave: entry 1527 (2026-12-24)

## 1527. moe serving tax is 2-3x versus flop-equivalent dense models: prefill and decode incur opposite sensitivities to expert load imbalance — mlsys serving analysis — https://proceedings.mlsys.org/paper_files/paper/2026/file/42a452cbafa9dd64e9ba4aa95cc1ef21-Paper-Conference.pdf
- Grade: A (peer-reviewed comprehensive decomposition)
- Bucket: moe-serving. The MoE tax decomposed: 2-3x worse than FLOP-equivalent dense models, with the counterintuitive twist that expert load imbalance which HARMS prefill can BENEFIT decode (fewer activated experts). Phase-dependent sign inversion again: a configuration that's wrong for one inference phase is right for the other. MoE serving economics don't reduce to single-number tuning.
