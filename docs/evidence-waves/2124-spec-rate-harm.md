# Wave: entry 2124 (2026-12-25)

## 2124. speculative decoding degrades rapidly at high request rates: latency escalates while disabled-speculation baselines survive — adaptive speculation depth required — serving measurement — https://arxiv.org/html/2406.14066v2
- Grade: A- (serving measurement)
- Bucket: serving-config. The request-rate dimension of the speculation tradeoff: at high arrival rates standard sd with fixed depth significantly degrades latency — the correct depth is load-dependent, reaching zero at saturation. Fixed speculation configuration is wrong somewhere in the operating range always. Reinforces that sd is an interactive-workload optimization, harmful under serving load.
