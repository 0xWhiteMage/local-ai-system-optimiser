# Wave: entry 4133 (2026-12-26)

## 4133. gb10 concurrent cpu gpu access totals 162.89 gb/s versus gpu-only 161.31: concurrent access cannot exceed what the gpu alone achieves confirming zero-sum memory bandwidth — measurement — https://github.com/parallelArchitect/gb10-uma-diagnostics

- Grade: B+ (community reproducible measurement)
- Bucket: dgx. The zero-sum confirmation measured on gb10: combined cpu gpu bandwidth cannot exceed what the gpu alone saturates proving memory bandwidth is a fixed shared budget — unified memory is zero-sum. Concurrent access is self-defeating. Bandwidth sharing is subtraction.
