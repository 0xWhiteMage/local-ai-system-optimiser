# Wave: entry 3850 (2026-12-26)

## 3850. gpu idle power depends on cuda context existence not resident memory: the context forces clocks to full speed at zero utilization adding 26-67w per gpu while vram allocation has no measurable effect — measurement — https://arxiv.org/html/2605.23918v2

- Grade: A (production telemetry plus controlled replication)
- Bucket: power-thermal. A significant production finding: the idle power cost blamed on resident models is actually a driver-level clock-holding artifact of the cuda context — recovered 95-100 percent by a driver flag with no latency penalty measured on h100 and a100. 335k production samples across 18 days plus controlled experiments on four architectures. Idle inference cost is configuration-induced not intrinsic. Relevant to the power targets but driver-flag manipulation is engine-owned territory.
