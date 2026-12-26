# Wave: entry 4251 (2026-12-26)

## 4251. readahead optimization achieves up to 59 percent startup improvement but optimal window size is workload-specific making default readahead wrong for most applications — measurement — https://www.kernel.org/doc/ols/2010/ols2010-pages-83-90.pdf

- Grade: B+ (controlled measurement)
- Bucket: linux-memory. The readahead optimization potential quantified: proper readahead tuning can halve startup time but the optimal value is application-specific making universal defaults suboptimal — readahead is workload-specific. Default is wrong. Tuning helps but varies.
