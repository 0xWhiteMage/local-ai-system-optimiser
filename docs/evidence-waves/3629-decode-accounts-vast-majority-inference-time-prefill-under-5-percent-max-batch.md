# Wave: entry 3629 (2026-12-26)

## 3629. the decode phase accounts for the vast majority of total inference time with prefill remaining below 5 percent even at maximum batch size: inference optimization is decode optimization — measurement — https://arxiv.org/html/2503.08311v2

- Grade: B+ (controlled measurement)
- Bucket: inference-physics. The phase-dominance quantified: even when batching amortizes prefill the cumulative decode iterations dominate wall time — prefill optimization has bounded impact. Time-proportion evidence matches the energy-proportion evidence. Decode is the inference problem.
