# Wave: entry 3759 (2026-12-26)

## 3759. mglru aging overhead is measurable in production with wall-clock cost per trigger varying across 11,500 invocations on real devices: generation management is not free — measurement — https://dl.acm.org/doi/10.1145/3828523.3857058

- Grade: A+ (production-scale measurement)
- Bucket: linux-memory. The mglru operational cost documented on production android devices across 30k device-hours: active aging consumes measurable cpu and the imbalance across memory cgroups means some workloads age faster than others — the algorithm requires per-workload correction at production scale. Reclamation policy has real operational cost. Even production-hardened mechanisms need workload-aware tuning.
