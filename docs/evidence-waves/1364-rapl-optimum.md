# Wave: entry 1364 (2026-12-24)

## 1364. rapl power capping has an interior efficiency optimum: 75w cap cuts power 40 percent raises performance per watt 29.1 and total energy 22 — controlled quantification — https://hal.science/hal-05805898v1
- Grade: A (systematic control-theoretic evaluation)
- Bucket: power-capping. CPU power capping mirrors the GPU U-shape: a 75W cap (vs 125W max) cuts power 40%, raises performance-per-watt 29.1% and reduces total workload energy 22% at the cost of 30% longer execution — an interior optimum exists because leakage/static power amortizes over runtime. But whole-node accounting dilutes the benefit: memory and platform static power don't scale with the cap.
