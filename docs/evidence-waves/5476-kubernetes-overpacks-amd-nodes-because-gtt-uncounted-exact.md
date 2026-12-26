# Wave: entry 5476 (2026-12-26)

## 5476. kubernetes schedulers overpack amd gpu nodes because pod memory limits exclude gtt usage making orchestration blind to half the actual memory consumption — production measurement — https://github.com/ROCm/legacy-rocm-build/issues/6370

- Grade: B+ (production measurement)
- Bucket: amd-evidence. The orchestration blindness: container memory limits do not bound gpu memory on amd apus making resource management broken — measured production.
