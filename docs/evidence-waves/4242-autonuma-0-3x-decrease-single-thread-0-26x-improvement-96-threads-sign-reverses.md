# Wave: entry 4242 (2026-12-26)

## 4242. autonuma causes 0.3x performance decrease single-threaded but 0.26x improvement at 96 threads: autonuma effect sign reverses with thread count making it workload-dependent not universally beneficial — measurement — https://dl.acm.org/doi/fullHtml/10.1145/3671016.3671380

- Grade: A- (controlled measurement)
- Bucket: linux-memory. The autonuma sign reversal documented: the same kernel feature helps or hurts depending on thread count making autonuma a workload-specific optimization not a universal improvement — autonuma is double-edged. Single threaded hurt. Multi threaded helped.
