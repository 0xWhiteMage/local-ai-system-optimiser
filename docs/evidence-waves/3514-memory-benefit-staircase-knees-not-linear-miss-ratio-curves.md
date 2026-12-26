# Wave: entry 3514 (2026-12-26)

## 3514. memory benefit curves are staircase-shaped: the first 2gb of cache can provide large improvement followed by flat regions then further dropoffs meaning marginal memory has zero value between working-set knees — measurement — https://files.usenix.org/s3fs-public/cdn/login_june_05_waldspurger.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The memory-value nonlinearity documented: adding memory helps only when crossing a working-set knee — continuous memory-value assumptions misallocate. Explains why memory additions sometimes show no benefit and sometimes dramatic ones: it depends which knee was crossed. Capacity planning should target knees not averages.
