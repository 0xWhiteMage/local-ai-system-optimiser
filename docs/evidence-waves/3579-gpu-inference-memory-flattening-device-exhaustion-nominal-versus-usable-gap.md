# Wave: entry 3579 (2026-12-26)

## 3579. edge gpu inference memory usage flattens for larger models because the device exhausts available memory: nominal 8gb yields under 7gb usable after os and background processes — measurement — https://dl.acm.org/doi/full/10.1145/3788870

- Grade: A- (peer-reviewed measurement)
- Bucket: measurement. The nominal-versus-usable memory gap documented on edge devices: over a gigabyte disappears to the system before any model loads — capacity planning on spec-sheet memory overcommits. Memory ceiling effects masquerade as model behavior in benchmarks. Validates headroom-accounting in memory advice.
