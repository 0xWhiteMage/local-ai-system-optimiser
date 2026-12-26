# Wave: entry 3345 (2026-12-26)

## 3345. production moe serving shows the busiest expert receiving 74 times the layer average tokens with imbalance ratios 2.5-10.6 across traces: per-step latency is gated by the slowest expert — measurement — https://dl.acm.org/doi/pdf/10.1145/3789240.3829201

- Grade: A- (production measurement)
- Bucket: moe-serving. The expert-skew magnitude quantified: moE latency is a max-statistic not a mean — cold gpus stall at combine barriers waiting for hot ones. Skew inflates the critical path 65 percent in the profiled case. Explains why moe serving underperforms theoretical estimates: production routing is far from balanced and barrier synchronization propagates the maximum.
