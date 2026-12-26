# Wave: entry 2789 (2026-12-26)

## 2789. eevdf scheduler costs 12-17 percent database throughput versus cfs — magnitude of a whole cpu generation — fixed by disabling place_lag and run_to_parity across all kernel versions architectures and cpu generations — amazon measurement — https://patchew.org/linux/20241017052000.99200-1-cpru@amazon.com/

- Grade: A- (production-grade measurement, kernel patch series)
- Bucket: linux-cpu. The scheduler regression quantified at cloud scale: a default kernel feature costs a cpu generation of database performance — and the fix is two feature flags, not hardware. Kernel version selection is a first-order performance decision for cpu-bound services, and the defaults are measurably wrong for database-shaped workloads. Inference serving shares the shape: bursty latency-sensitive threads among batch workers.
