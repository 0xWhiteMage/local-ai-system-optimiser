# Wave: entry 3175 (2026-12-26)

## 3175. openai production measurement: median query consumes 0.33 watt-hours when footprint includes idle capacity cooling and validation machines — first-party fleet measurement — https://cdn.openai.com/pdf/inference-energy-and-water-use.pdf

- Grade: A (first-party production measurement)
- Bucket: energy. The inference-energy accounting boundary documented by the largest operator: per-query cost is dominated by allocation of fixed infrastructure, not marginal compute — means are heavily skewed by power users making medians the representative statistic. Energy-per-token claims require specifying the accounting boundary: marginal cost and allocated cost differ structurally.
