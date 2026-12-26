# Wave: entry 4900 (2026-12-26)

## 4900. cpu gpu co-execution on apple silicon pays 20-24 millisecond fixed dispatch cost regardless of chip generation making fine-grained splitting uneconomic — measurement — https://arxiv.org/abs/2607.22785

- Grade: B+ (measurement, M1 through M4)
- Bucket: apple-silicon. The dispatch floor: co-execution fixed cost of 20ms plus means only large matmuls benefit from splitting making decode granularity inherently unfavorable — fixed cost. generation-stable.
