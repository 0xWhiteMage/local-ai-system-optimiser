# Wave: entry 3954 (2026-12-26)

## 3954. performance variation across nominally identical processors reaches 20 percent on production clusters and hardware power constraints magnify variation up to 4x: silicon heterogeneity is first-order — measurement — https://www2.cs.arizona.edu/~amarathe/papers/marathe_e2sc2017.pdf

- Grade: A- (production measurement)
- Bucket: measurement. The silicon-variance finding: identical skus perform differently due to manufacturing variation so single-machine measurements do not transfer even to identical hardware — power capping amplifies the variance. Hardware heterogeneity invalidates cross-machine comparisons. Benchmark replication needs multiple physical samples.
