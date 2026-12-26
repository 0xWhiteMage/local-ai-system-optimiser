# Wave: entry 4113 (2026-12-26)

## 4113. optimal model loading strategy is memory-pressure-ratio dependent: mmap wins at moderate pressure reducing load time 29 percent while streaming collapses throughput to 0.64 tokens per second when memory-bound — measurement — https://doi.org/10.1109/eecsi71504.2026.11801577

- Grade: B+ (controlled measurement)
- Bucket: serving. The loading strategy dependency quantified: correct loader selection requires measuring memory pressure at startup because each strategy wins in a different regime making static loading configuration wrong most of the time — model loading is a pressure-conditional decision. Loading strategy is state-dependent. Mmap wins in the middle.
