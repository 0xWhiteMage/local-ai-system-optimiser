# Wave: entry 4157 (2026-12-26)

## 4157. psi measures proportion of compute potential lost to resource stalls unlike fault counts which conflate startup with pressure: memory offloading requires psi-grade signals not fault counting — measurement — https://doi.org/10.1145/3746651

- Grade: A+ (production measurement)
- Bucket: linux-memory. The psi advantage documented: fault counts cannot distinguish memory pressure from normal operation making psi the correct signal for memory management decisions — memory pressure measurement requires lost-work accounting. Fault counts are misleading. Psi measures actual damage.
