# Wave: entry 4238 (2026-12-26)

## 4238. prefix cache hit rate declines from near 100 percent within one minute to 19 percent beyond an hour: cache effectiveness is time-limited making cache benefit depend on request inter-arrival time — measurement — https://junchengyang.com/publication/arxiv/agentWorkload.pdf

- Grade: A- (production measurement)
- Bucket: serving. The cache time decay quantified: cache value drops 5x over an hour making cache optimization only effective for rapid-fire workloads not interactive human-paced use — cache is time-limited. Slow users get no benefit. Cache retention varies.
