# Wave: entry 3017 (2026-12-26)

## 3017. radv vulkan drops memory clock to 456-772mhz under generation while rocm holds 1249: backend performance asymmetry is partly a power-management artifact of the driver not the kernel — measurement — https://github.com/victoralcazardev/rx7900xtx-local-llm/blob/main/docs/measurements/engines.md

- Grade: B+ (controlled measurement)
- Bucket: amd. The backend-gap decomposition: vulkan decode collapse at depth is a clock-management artifact — the driver downclocks memory under exactly the bandwidth-bound workload — while a real kernel-quality gap remains after pinning. Backend comparisons confound power management with implementation quality. Validates amdpower remaining experimental: clock behavior is backend-and-driver-version dependent.
