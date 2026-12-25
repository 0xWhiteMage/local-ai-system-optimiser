# Wave: entry 2130 (2026-12-25)

## 2130. heterogeneous-memory disaggregated serving: cheap gddr mesh prefill plus hbm decode beats homogeneous at 3.5-4.8x goodput-per-dollar — cost-normalized measurement — https://arxiv.org/abs/2606.29986
- Grade: A- (cost-normalized measurement)
- Bucket: serving-config. The economics of phase-appropriate hardware: prefill is compute-bound so cheap wide-parallel silicon serves it; decode needs hbm. Cost-normalized, the heterogeneous split dominates — but only once prefill saturates a single high-end chip (8b+ models). Below that, disaggregation loses. The architecture question is model-size-and-traffic dependent with measured crossovers.
