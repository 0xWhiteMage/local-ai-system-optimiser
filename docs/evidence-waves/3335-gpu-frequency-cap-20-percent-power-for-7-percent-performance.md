# Wave: entry 3335 (2026-12-26)

## 3335. frequency capping reclaims up to 20 percent peak power for maximum 7 percent performance loss but sensitivity varies per model: gpt-neox loses nothing while bloom loses 5 percent at the same cap — measurement — https://arxiv.org/abs/2308.12908

- Grade: A- (peer-reviewed measurement)
- Bucket: gpu-power. The power-performance superlinearity quantified: small frequency reductions buy disproportionate power because voltage scales with frequency. But the trade is model-dependent — architecture determines whether compute or memory binds. Power capping is reactive and leaks prompt peaks while frequency capping is proactive — control mechanism choice matters as much as the level.
