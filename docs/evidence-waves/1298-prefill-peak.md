# Wave: entry 1298 (2026-12-24)

## 1298. prefill theoretical-peak analysis: 50k-context prefill costs 14.1 seconds of pure compute on a100; quadratic attention dominates the gap — deployability analysis — https://arxiv.org/abs/2405.08944
- Grade: A- (FLOP-exact theoretical peak analysis validated against implementations)
- Bucket: prefill-scaling. Long-context prefill cost decomposition: a 50K prompt on a 34B model needs 4.33 PFLOP — 14.1 seconds of theoretical-peak A100 compute — versus 0.89s at 4K. The quadratic attention term dominates the difference. Achieving 70% of theoretical peak is typical for well-implemented CUDA — the gap between theory and practice is bounded and measurable.
