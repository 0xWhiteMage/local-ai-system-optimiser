# Wave: entry 3108 (2026-12-26)

## 3108. contiguous kv memory layout achieves 83.5 percent bandwidth utilization versus 78.2 percent for standard mha despite identical bytes: layout determines achievable bandwidth — nsight measurement — https://dl.acm.org/doi/10.1145/3801487.3801812

- Grade: A- (peer-reviewed measurement)
- Bucket: decode-physics. The layout-bandwidth coupling measured: the same bytes read contiguously deliver more bandwidth than scattered — effective bandwidth is an access-pattern property, not just a hardware property. Explains part of achieved-bandwidth variance across engines: their memory layouts differ. Bandwidth optimization is partly a memory-layout problem.
