# Wave: entry 4025 (2026-12-26)

## 4025. optimal model loading strategy depends on memory pressure ratio: mmap wins at moderate pressure lazy penalizes ttft streaming collapses throughput and caching doubles rss — no single strategy dominates — measurement — https://doi.org/10.1109/eecsi71504.2026.11801577

- Grade: A- (peer-reviewed measurement)
- Bucket: serving. The loading strategy landscape quantified: each loading mechanism has a failure mode at some pressure ratio making static loading configuration wrong for varying conditions — dynamic selection by measured pressure ratio is the correct design. Model loading is pressure-dependent. Loading strategy is a runtime decision.
