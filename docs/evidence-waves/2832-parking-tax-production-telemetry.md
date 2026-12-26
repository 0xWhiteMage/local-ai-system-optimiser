# Wave: entry 2832 (2026-12-26)

## 2832. the model parking tax production measurement: cuda context forces dvfs transition holding sm clock at full speed at zero utilization adding 26-67w per gpu while vram allocation has no measurable effect — disable_perf_boost recovers 95-100 percent — 18 days telemetry 335k samples — https://arxiv.org/html/2605.23918

- Grade: A (production telemetry plus controlled cross-architecture measurement)
- Bucket: power-energy. The idle-power decomposition validated at production scale: the context not the memory is the tax — vram slope statistically zero, cuda-active phase cost scales per-context. A single driver flag recovers nearly all of it with no measured latency penalty — one of the rare free lunches in the entire ledger. datacenter-scale extrapolation: 460 gwh per year recoverable. Note the tension with persistence-mode benefits — the correct configuration keeps the driver resident but disables the boost.
