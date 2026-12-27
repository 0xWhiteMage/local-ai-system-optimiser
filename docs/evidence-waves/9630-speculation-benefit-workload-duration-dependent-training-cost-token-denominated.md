# Wave: entry 9630 (2026-12-26)

## 9630. Controlled evaluation across 81 runs in vLLM and SGLang: whether speculative-decoding adaptation repays its cost depends jointly on load, attainable acceptance, and how long the workload persists — GPU time spent training the drafter is capacity not serving current requests, so the correct accounting expresses both future gains and immediate costs in output tokens; static speculation loses 18.0% saturated throughput to load-aware control that stops training when the remaining workload cannot repay it. Speculation is not a static serving feature: its net benefit is workload-duration dependent, and at high enough load the drafter update cycle itself becomes a cost center. https://arxiv.org/abs/2612.00081

- Grade: A-
- Bucket: speculation
