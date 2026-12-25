# Wave: entry 1981 (2026-12-25)

## 1981. serving memory leak rates quantified with confidence intervals: vllm standalone plus 1.8 kb/h, triton-wrapped plus 157 kb/h — the leak lives in the wrapper not the engine — 36-hour statistical campaign — https://arxiv.org/html/2606.11916
- Grade: A (statistically rigorous: Mann-Kendall, Theil-Sen with CIs, FDR correction)
- Bucket: measurement. The software-aging evidence sharpened into numbers: leaks are real but small in the engine itself — the naive pytorch baseline leaks 17x faster and the serving wrapper 87x faster than vllm standalone. At these rates monthly restarts are precaution not necessity. The driver-level memory showed bounded oscillation rather than growth — host ram is where aging lives. Operational posture updated: leak severity is deployment-configuration-dependent, so the periodic-restart advice should scale with the wrapper stack, not the engine.
