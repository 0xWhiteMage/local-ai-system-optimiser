# Wave: entry 4065 (2026-12-26)

## 4065. hugepages degrade 99th percentile latency 42x and 99.9th percentile 29x versus base pages: tail latency cost is the dominant hugepage penalty invisible in throughput averages — measurement — https://www.alexdelis.eu/Publications/MDR-Systor19.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The thp tail cost replicated: percentile latency degrades by tens of multiples under hugepages while averages look acceptable making thp evaluation methodology-sensitive — hugepage verdicts depend on which statistic you measure. Thp trades tail for mean. Latency shape matters more than latency average.
