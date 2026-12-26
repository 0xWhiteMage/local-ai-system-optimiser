# Wave: entry 3548 (2026-12-26)

## 3548. the default oom killer operates at process level without container-aware semantics producing imperfect victim locality and collateral kills of processes outside the offending container — measurement — https://doi.org/10.1109/tsc.2026.3698682

- Grade: B+ (controlled measurement)
- Bucket: linux-memory. The oom victim-selection blindness documented: shared-kernel pressure confuses footprint-based selection because the largest consumer is not the cause — the kubernetes eviction inversion replicated at kernel mechanism level. Critical sidecars die alongside offenders. Validates inference-victim structural exposure: inference processes are large by design.
