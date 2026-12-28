# Wave: entry 9851 (2026-12-26)

## 9851. MORE-MoE edge-collaborative inference analysis: predictive expert offloading effectiveness depends on accurate and timely prediction under constrained resources, and auxiliary shadow-model approaches face a direct trade-off between the predictor memory footprint and prediction accuracy — the predictor consumes part of the very memory budget the offloading architecture exists to save. The resolution is precision allocation by function: aggressively quantize routed experts while retaining higher precision for route-sensitive components, plus candidate widening across lightweight workers. Meta-computation costs are never free in memory-constrained systems: every prediction, speculation, and routing structure pays rent in the budget it optimises, and naive implementations can consume the entire benefit. Precision should follow sensitivity — uniform precision across functionally-different components misallocates the scarcest resource. https://arxiv.org/abs/2612.20491

- Grade: A-
- Bucket: quantization-compression
