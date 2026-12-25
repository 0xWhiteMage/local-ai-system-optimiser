# Wave: entry 1823 (2026-12-25)

## 1823. zswap and zram cost real time even in their intended regime: total execution 2401s uncompressed versus 2648 with zswap — cloud measurement — https://doi.org/10.1145/3828523.3857053
- Grade: A- (peer-reviewed measurement)
- Bucket: memory-management. Compression is never free even when it works: roughly 10 percent execution-time overhead in the regime zswap is designed for. The capacity-versus-time tradeoff is measurable on both sides — validates the read-only posture: whether compression wins depends on whether the alternative is swap io or oom, which is workload-specific. Nothing universal to automate.
