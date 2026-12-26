# Wave: entry 3174 (2026-12-26)

## 3174. linux core operation latencies have worsened or fluctuated over the years: select is 100 percent slower than two years prior in the measurement window — longitudinal analysis — https://dl.acm.org/doi/10.1145/3341301.3359640

- Grade: A (peer-reviewed longitudinal measurement)
- Bucket: linux-kernel. The kernel-evolution hazard documented: core operations regress silently as subsystems accrete features — newer is not categorically faster even for primitive operations. Validates both directions of the kernel-version evidence: longitudinal gains exist in aggregate while individual operations regress. Version-sensitive benchmarking is mandatory because the os underneath is a moving target.
