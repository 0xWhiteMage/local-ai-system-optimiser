# Wave: entry 2209 (2026-12-25)

## 2209. prefill-decode dominance crossover exists at a critical input length: decode dominates short inputs, prefill beyond roughly 2k tokens — quadratic versus linear complexity — systematic measurement — https://arxiv.org/html/2512.01644
- Grade: A- (systematic measurement)
- Bucket: serving-config. The phase-importance inversion measured: which phase matters depends on input length — optimization effort must target the dominant phase for your traffic shape. Decode latency per step largely stable regardless of input length; prefill grows quadratically. Traffic mix determines the bottleneck, yet another workload-shaped operating point with a measurable crossover.
