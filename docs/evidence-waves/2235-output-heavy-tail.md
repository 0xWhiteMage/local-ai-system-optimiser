# Wave: entry 2235 (2026-12-25)

## 2235. output lengths are heavy-tailed even per-prompt: same prompt sampled 100 times yields p99/p50 ratios averaging 10.77 — termination rate varies across generation trajectories — measurement — https://proceedings.mlr.press/v306/zheng26ae.html
- Grade: A- (controlled distributional measurement)
- Bucket: serving-config. The output-length uncertainty is intrinsic not just statistical: identical prompts produce wildly different lengths — generation is genuinely stochastic at the length level. Length prediction for scheduling faces a fundamental variance floor: even perfect per-prompt knowledge leaves 10x tail ratios. Scheduling must handle uncertainty, not just prediction error.
