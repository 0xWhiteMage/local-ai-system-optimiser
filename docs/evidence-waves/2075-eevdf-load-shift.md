# Wave: entry 2075 (2026-12-25)

## 2075. eevdf behavior shifts with load: fairness-dominated at low load, completion-dominated at high load — tuning cannot be consistent across both — scheduler analysis — https://arxiv.org/abs/2508.15703
- Grade: A- (controlled analysis)
- Bucket: cpu-scheduler. The scheduler's implicit policy changes with system load — meaning any measurement of scheduler behavior is load-state-specific, and any tuning optimal at one load is wrong at another. Inference hosts oscillate between idle and saturated — they live in both regimes. Static scheduler tuning cannot serve both; the kernel's dynamic compromise is hard to beat with static configuration.
