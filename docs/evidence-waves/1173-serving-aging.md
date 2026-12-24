# Wave: entry 1173 (2026-12-24)

## 1173. llm serving memory leaks are tens of kb per hour and deployment-dependent; vram fragmentation not significant over 36 hours — software aging study — https://arxiv.org/abs/2606.11916
- Grade: A (peer-reviewed, 36-hour continuous observation, Theil-Sen slope estimates with confidence intervals)
- Bucket: serving-aging. Process-private memory leaks in LLM serving run +1.8 to +157 KB/h depending on deployment (two orders of magnitude apart) — real but small; surprisingly, VRAM fragmentation showed NO significant trend over 36 hours of heterogeneous requests. Long-running serving degradation is a slow-leak phenomenon, not a fragmentation one — restart cadence can be measured in weeks, not hours.
