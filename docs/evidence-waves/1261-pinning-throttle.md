# Wave: entry 1261 (2026-12-24)

## 1261. pinning a single thread to one p-core triggers thermal throttling and degrades performance — hybrid pinning study — https://doi.org/10.5753/sscad.2025.16763
- Grade: B+ (controlled ten-configuration comparison with perf-instrumented energy)
- Bucket: hybrid-scheduling. A counterintuitive pinning hazard measured: concentrating a serial workload on a single fixed P-core raises that core's temperature enough to trigger throttling, degrading performance below the unpinned baseline. Best results came from P-core-SET affinity (letting the scheduler rotate within fast cores), not single-core pinning — even on hybrid parts, affinity should bound sets, not singletons.
