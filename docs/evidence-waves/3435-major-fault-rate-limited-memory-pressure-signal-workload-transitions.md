# Wave: entry 3435 (2026-12-26)

## 3435. elevated major fault counts may result from workload startup or working-set transitions rather than memory shortage and a given fault rate means different things on different backends: counters cannot distinguish pressure — analysis — https://cacm.acm.org/research-highlights/tmo-transparent-memory-offloading-in-datacenters/

- Grade: A (peer-reviewed production analysis)
- Bucket: linux-memory. The pressure-signal invalidation documented: traditional vmstat counters conflate normal operation with distress — psi exists precisely because fault counts are uninterpretable. Validates the doctor reading psi directly rather than inferring from fault rates. The kernel added the right metric because the old ones lie.
