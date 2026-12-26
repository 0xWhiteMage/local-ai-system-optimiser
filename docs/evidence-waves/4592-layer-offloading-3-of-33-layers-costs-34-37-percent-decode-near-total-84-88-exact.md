# Wave: entry 4592 (2026-12-26)

## 4592. offloading just 3 of 33 transformer layers from gpu already cuts decode throughput by 34-37 percent with near-total offloading incurring an 84-88 percent penalty making partial offload nonlinearly costly — measurement — https://kth.diva-portal.org/smash/get/diva2:2109971/FULLTEXT01.pdf

- Grade: B+ (controlled measurement, thesis)
- Bucket: serving. The offload penalty curve exact: even small offload fractions cost disproportionate decode throughput because pcie streaming serializes with compute — 9 percent offload costs 35 percent. Nonlinear. Last resort only.
