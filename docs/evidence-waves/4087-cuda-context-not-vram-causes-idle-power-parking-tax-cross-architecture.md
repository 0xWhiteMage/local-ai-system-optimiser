# Wave: entry 4087 (2026-12-26)

## 4087. idle gpu power depends on cuda context existence not resident vram: the context forces full sm clock at zero utilization adding 26-67w across four architectures while allocated memory has no measurable effect — measurement — https://arxiv.org/html/2605.23918v2

- Grade: A (production telemetry plus controlled measurement)
- Bucket: power. The parking tax mechanism validated across h100 a100 l40s and b200: unloading weights saves nothing but destroying the cuda context saves tens of watts making idle power a software architecture decision not a capacity cost — gpu idle cost is context-induced. Keeping models warm is free. Keeping contexts alive is expensive.
