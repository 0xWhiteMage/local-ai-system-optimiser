# Wave: entry 3804 (2026-12-26)

## 3804. completion tokens cost 335x the energy of prompt tokens in cached batch-1 serving with a three-term linear model fitting 17,250 tasks at r-squared 0.961: energy optimization is decode optimization — measurement — https://cs.stanford.edu/~vincewu8/neurips-energy-paper.pdf

- Grade: A- (large-scale measurement)
- Bucket: power-thermal. The energy law quantified: inference energy decomposes into linear per-token coefficients with decode dominating so heavily that prefill optimization is nearly irrelevant to total energy — kv cache growth adds a third term at 1.7e-5 j per token-pair. Energy accounting can be parameterized rather than measured per deployment. Decode energy is the whole game.
