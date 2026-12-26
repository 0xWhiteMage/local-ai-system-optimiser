# Wave: entry 4589 (2026-12-26)

## 4589. prefill deflection to decode nodes reduces p95 ttft by up to 81 percent and raises slo attainment by up to 79 percent by eliminating inter-node kv transfer making transfer elimination not compute isolation the mechanism — measurement — https://arxiv.org/html/2607.02043

- Grade: B+ (controlled measurement, production traces)
- Bucket: serving. The disaggregation mechanism inversion confirmed: the win comes from eliminating transfer and queuing not compute isolation since prefill execution is only 2-23 percent of tail ttft — 81 percent ttft reduction. Transfer elimination. Not isolation.
