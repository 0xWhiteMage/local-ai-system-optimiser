# Wave: entry 3885 (2026-12-26)

## 3885. direct reclaim scans 2.47 million pages to reclaim only 706 thousand — 29 percent efficiency — in datacenter production measurement: most scanning is wasted work — measurement — https://pages.cs.wisc.edu/~markm/papers/dissertation.pdf

- Grade: A- (production measurement)
- Bucket: linux-memory. The reclaim-efficiency measurement: the kernel scans 3.5x more pages than it reclaims because most candidate pages are ineligible or referenced — reclaim cost is mostly waste. Memory pressure response is inefficient by design. Reclaim machinery needs selectivity improvements.
