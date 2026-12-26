# Wave: entry 3349 (2026-12-26)

## 3349. google shared clusters run cpi-based interference detection fleetwide because linux has few defenses against cache and memory-bus interference: throttling perpetrators restores victim performance — production system — https://doi.org/10.1145/2465351.2465388

- Grade: A (production deployment)
- Bucket: linux-scheduler. The interference-management necessity documented: cycles-per-instruction is the interference signal — victims show elevated cpi before latency degrades measurably. Google concluded the kernel cannot isolate shared microarchitecture resources so detection-plus-throttling is the only operational answer. Validates the cpu-isolation-structurally-insufficient evidence from the production side.
