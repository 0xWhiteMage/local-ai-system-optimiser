# Wave: entry 3033 (2026-12-26)

## 3033. numactl policies achieve only 1.02-1.08x geometric mean speedup versus 2.6x for explicit numa-aware placement: os placement knobs cannot recover what application-level placement provides — 144-configuration sweep — https://arxiv.org/html/2611.07105

- Grade: A- (peer-reviewed measurement)
- Bucket: numa. The os-versus-application placement result: generic numa policy knobs are nearly worthless because they cannot encode tensor-sharding semantics — the application must place memory with knowledge of what it is. Validates read-only numa advisory over system-level pinning: the benefit lives where the os cannot reach. System tuning cannot substitute for application awareness.
