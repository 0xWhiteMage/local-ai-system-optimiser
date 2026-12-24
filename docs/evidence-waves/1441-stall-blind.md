# Wave: entry 1441 (2026-12-24)

## 1441. cpus run at maximum frequency even when 90 percent of cycles are memory-stalled: stall-aware dvfs improves performance-per-energy 26-67 percent — workload-driven measurement — https://research.spec.org/icpe_proceedings/2021/companion/p95.pdf
- Grade: A (peer-reviewed controlled measurement)
- Bucket: frequency-scaling. The utilization-signal failure quantified: processors sit at maximum clock even when ~90% of active cycles are stalled waiting for memory — utilization-based DVFS cannot distinguish busy-computing from busy-waiting. Memory-stall-aware frequency selection improves performance-per-energy 26-67% on memory-intensive workloads. Inference decode is exactly this workload class: frequency demand signals misread memory-bound work.
