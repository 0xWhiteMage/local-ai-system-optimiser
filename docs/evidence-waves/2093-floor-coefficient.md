# Wave: entry 2093 (2026-12-25)

## 2093. bandwidth floors are computable but achieved floors are hardware-specific: the analytic floor ratio varies 3x across gpus for identical decode — floor-and-ceiling cross-study — https://arxiv.org/html/2605.30571
- Grade: A (controlled study)
- Bucket: measurement. Methodology refinement: you can compute the theoretical memory floor for any decode configuration, but the achievable fraction is a hardware property that must be measured — ranging 27-81 percent across gpus. Predicting decode speed requires both the arithmetic AND a hardware-specific efficiency coefficient. Explains why cross-hardware tok/s predictions fail even with correct bandwidth math.
