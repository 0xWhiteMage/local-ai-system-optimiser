# Wave: entry 3132 (2026-12-26)

## 3132. across nine hyperscale workloads 90 percent of bandwidth is contributed by less than 10 percent of memory capacity over 30 seconds: memory usage is extremely skewed — fleet measurement — https://arxiv.org/abs/2303.08396

- Grade: A- (peer-reviewed fleet measurement)
- Bucket: memory-internals. The bandwidth-concentration measured at fleet scale: most memory is cold most of the time while a small fraction serves nearly all traffic — capacity and bandwidth are different resources with different distributions. Validates memory tiering economics: the hot fraction is small enough to fit in fast memory. Explains why capacity expansion via slow tiers works better than bandwidth arithmetic suggests.
