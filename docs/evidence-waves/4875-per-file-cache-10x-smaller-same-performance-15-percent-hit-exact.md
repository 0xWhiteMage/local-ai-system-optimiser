# Wave: entry 4875 (2026-12-26)

## 4875. utility-based per-file cache partitioning achieves equal io performance with 10x smaller cache occupancy and 15 percent higher hit rates because marginal utility guides allocation not size — measurement — https://www.cse.iitb.ac.in/~prateeks/content/paper.pdf

- Grade: B+ (controlled measurement)
- Bucket: linux-memory. The cache size inflation: the default page cache overallocates massively because utility is hit-rate-marginal not size-linear making memory reclaimable without io cost — 10x waste. positive class for reclaim.
