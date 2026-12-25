# Wave: entry 2184 (2026-12-25)

## 2184. azure production arrivals are gamma-distributed with coefficient of variation shifting sharply every 20 minutes: 213-day trace — poisson assumptions structurally wrong — production trace analysis — https://arxiv.org/abs/2609.20957
- Grade: A- (production trace analysis)
- Bucket: serving-config. The arrival-process evidence at production scale: not poisson, and not even stably non-poisson — the distribution shape itself is nonstationary at 20-minute timescales. Capacity models built on fixed arrival assumptions are wrong in time-varying ways. Serving headroom must be sized for the bad windows, not the average case.
