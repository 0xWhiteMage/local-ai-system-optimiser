# Wave: entry 2280 (2026-12-25)

## 2280. imbalanced reclaim in mglru is a production-scale problem: active aging mitigation measured across 30000 device-hours of field telemetry — production study — https://doi.org/10.1145/3828523.3857058
- Grade: A (production-scale measurement)
- Bucket: memory-management. Reclaim-balance matters at scale: memory reclaim across cgroups/generations is uneven in ways that hurt real user experience, and fixing it measurably helps. The kernel's memory-management behavior remains an active development frontier — kernel version is a performance variable for memory-constrained inference too.
