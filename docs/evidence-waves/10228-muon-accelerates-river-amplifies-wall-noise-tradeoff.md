# Wave: entry 10228 (2026-12-26)

## 10228. River-valley loss-landscape analysis of the Muon optimizer: useful training progress occurs along a flat low-curvature bulk subspace (the river) while high-curvature dominant directions form steep valley walls inducing oscillations. Muon's orthogonalization accelerates river progress by increasing the bulk component — but the SAME mechanism amplifies dominant-direction noise, causing oscillatory trajectories. The benefit and the cost are the same mechanism: geometric whitening cannot distinguish progress-direction from noise-direction when both live in the dominant subspace. Optimizer improvements are tradeoffs within a fixed geometric budget, not free lunches — the empirical gains in practice reflect regimes where river acceleration dominates wall noise. Optimizer choice is landscape-conditional: the same update rule helps or hurts depending on the curvature structure of the loss at the current training stage. Matches the weight-decay-favors-schoolbook evidence: training-time mechanisms interact with structure in ways that invert naive efficiency intuition. https://arxiv.org/abs/2605.22432

- Grade: A
- Bucket: correctness-validation
