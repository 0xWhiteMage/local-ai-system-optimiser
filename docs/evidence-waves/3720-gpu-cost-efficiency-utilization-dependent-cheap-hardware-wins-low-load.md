# Wave: entry 3720 (2026-12-26)

## 3720. cost efficiency inverts with utilization: l4 hardware beats h100 at low request rates because utilization dominates while h100 wins at high rates: hardware selection is a load-dependent decision — measurement — https://arxiv.org/pdf/2404.14527v4.pdf

- Grade: B+ (controlled measurement)
- Bucket: serving. The cost-utilization inversion documented: expensive hardware is cost-efficient only when utilized so the cheapest gpu depends on the operating point not the price list — underutilized h100 incurs exorbitant cost per token. Slo tightness changes the ranking because latency requirements force larger instances. Cost optimization requires matching hardware to load.
