# Wave: entry 2172 (2026-12-25)

## 2172. serving memory leak rates measured across deployments: vllm standalone 1.8kb per hour versus triton-wrapped 157kb per hour — wrapper not engine carries the leak — 36-hour measurement — https://arxiv.org/html/2606.11916
- Grade: A- (36-hour controlled measurement)
- Bucket: serving-config. The leak attribution measured: the serving wrapper leaks 87x faster than the engine it wraps — deployment-shape determines aging, not the engine. All three deployments leak statistically-significantly though — no serving stack is ageless, but magnitudes are operational-non-concern on monthly timescales (1-110mb per 30 days). Periodic restart cadence can be evidence-calibrated rather than superstitious.
