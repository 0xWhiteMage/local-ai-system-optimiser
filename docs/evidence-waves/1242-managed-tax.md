# Wave: entry 1242 (2026-12-24)

## 1242. managed-memory tax is access-pattern dependent: dense convolution within 1 percent of native but sparse embedding lookups 2.6-3x slower even in hbm — beyond the hbm wall — https://dl.acm.org/doi/10.1145/3816891.3834901
- Grade: A (peer-reviewed, framework-agnostic interposer, coefficient of variation under 0.7%)
- Bucket: oversubscription. Managed memory costs even before oversubscription: dense access within 1% of native cudaMalloc but sparse/irregular access 2.6-3x slower entirely inside HBM. Crossing the HBM limit, throughput falls 3.85x approaching capacity and 11.5x beyond — successful but catastrophically slow. The heaviest in-HBM tax falls on the workload that spills most gracefully: access pattern determines both costs.
