# Wave: entry 3359 (2026-12-26)

## 3359. elevated major fault counts result from workload startup or working-set transitions rather than memory shortage: the canonical pressure signal confounds cause — analysis — https://cacm.acm.org/research-highlights/tmo-transparent-memory-offloading-in-datacenters/

- Grade: A (production analysis)
- Bucket: linux-memory. The fault-count fallacy documented at fleet scale: major faults measure cache misses not pressure — a healthy startup looks identical to a thrashing system in the counter. Psi measures stall time directly which is why facebook standardized on it. Validates the psi-detection integration with the mechanistic reason counters mislead.
