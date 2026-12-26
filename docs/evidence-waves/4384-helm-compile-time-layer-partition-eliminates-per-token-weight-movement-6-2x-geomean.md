# Wave: entry 4384 (2026-12-26)

## 4384. compile-time contiguous layer partitioning across cpu-gpu eliminates per-token weight movement reducing cross-device traffic to single activation transfer achieving 6.2x geomean over streaming baselines — measurement — https://mpslab-asu.github.io/publications/papers/Khedkar2026CASES.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: serving. The offload architecture finding: static partitioning beats streaming by eliminating repeated transfers making offload viable when compile-time planned — streaming wastes. Partitioning wins. Offload design matters.
