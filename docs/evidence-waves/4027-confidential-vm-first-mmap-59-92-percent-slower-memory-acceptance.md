# Wave: entry 4027 (2026-12-26)

## 4027. confidential vm initial memory population costs 59-92 percent more than normal vms due to memory acceptance: model loading pays a confidentiality tax exactly on the mmap path — measurement — https://dse.in.tum.de/wp-content/uploads/2024/11/sigmetrics25summer-CVM-Explained.pdf

- Grade: A (sigmetrics peer-reviewed measurement)
- Bucket: linux-memory. The cvm memory population tax replicated: memory acceptance during first touch makes confidential vm model loading nearly double cost while steady-state differences are small — deployment architecture determines loading cost. Memory population is security-bound. Loading performance is vm-type-dependent.
