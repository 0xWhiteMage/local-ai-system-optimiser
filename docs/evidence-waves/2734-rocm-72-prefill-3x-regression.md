# Wave: entry 2734 (2026-12-26)

## 2734. rocm 7.2 regression measured: prefill 1648 to 545 tok/s versus 6.4.4 — three times slower prefill while decode unchanged — phase-selective — upstream report — https://github.com/ROCm/rocm-systems/issues/2865

- Grade: B+ (upstream reproducible regression)
- Bucket: amd-driver. The phase-selectivity of driver regressions documented: decode bit-identical across versions (72.96 versus 73.21) while prefill collapsed 3x — a version comparison measured only on decode would report no regression. Validates the measure-per-phase rule with a live example, and the driver-version pinning instinct for amd inference: upgrading the compute stack is a performance experiment requiring per-phase measurement, not maintenance.
