# Wave: entry 2090 (2026-12-25)

## 2090. bandwidth utilization falls as bandwidth rises: l4 reaches 81 percent of its memory floor while h100 reaches only 27 — faster memory yields diminishing decode returns — 44-cell study — https://arxiv.org/html/2605.30571
- Grade: A (controlled cross-hardware study)
- Bucket: gpu-memory. The mechanism quantified precisely: the fraction of achievable bandwidth falls inverse to peak bandwidth — bigger memory pipes are proportionally less usable by batch-1 decode because latency and overheads dominate the slack. Explains the gb10-versus-datacenter reality: a 273 gb/s unified-memory machine captures more of its theoretical bandwidth than an h100 does of its 3350. Hardware comparisons by spec bandwidth mislead doubly — peak is unachievable and increasingly so at the high end.
