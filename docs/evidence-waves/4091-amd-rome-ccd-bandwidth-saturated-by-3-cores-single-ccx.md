# Wave: entry 4091 (2026-12-26)

## 4091. amd rome memory bandwidth per ccd is saturated by only 3 cores of a ccx: memory-bound workloads gain nothing from the fourth core making core count irrelevant beyond saturation — measurement — https://arxiv.org/abs/2204.03290

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The core saturation point measured on amd rome: memory bandwidth ceiling is reached by a fraction of available cores meaning memory-bound application performance is core-count-independent past saturation — adding threads cannot add bandwidth. Memory bandwidth is a shared ceiling. Thread count is not bandwidth.
