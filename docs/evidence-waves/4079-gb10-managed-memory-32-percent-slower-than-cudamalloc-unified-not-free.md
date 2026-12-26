# Wave: entry 4079 (2026-12-26)

## 4079. gb10 managed memory reads at 164.9 gb/s versus 241.5 gb/s for cudaMalloc with prefetch hints failing to close the gap: allocation path determines bandwidth even on unified memory — measurement — https://ryukijano.github.io/work/cuda-blackwell-labs

- Grade: B+ (reproducible independent measurement)
- Bucket: dgx. The unified memory illusion quantified on gb10: managed memory convenience costs 32 percent bandwidth and even explicit prefetch advice cannot recover it making allocation strategy a first-order performance decision on unified architectures — unified memory is not uniform memory. Allocation is a bandwidth choice. Convenience costs bandwidth.
