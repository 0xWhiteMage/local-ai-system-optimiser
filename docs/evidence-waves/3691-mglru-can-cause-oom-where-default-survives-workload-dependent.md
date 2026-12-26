# Wave: entry 3691 (2026-12-26)

## 3691. mglru consistently results in out-of-memory errors in workloads where the default policy achieves best throughput: newer reclaim policy is not uniformly safer — measurement — https://arxiv.org/html/2502.02750v1

- Grade: B+ (controlled measurement)
- Bucket: linux-memory. The mglru regression evidence documented: the newer mechanism is more aggressive in ways that convert pressure into oom for some workload shapes — reclaim policy selection is a reliability decision not just performance. Validates the mglru-variance findings. No memory management policy is strictly dominant.
