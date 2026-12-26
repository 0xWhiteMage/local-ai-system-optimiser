# Wave: entry 4002 (2026-12-26)

## 4002. cost and energy per token diverge across gpu instances: the cheapest instance has the highest energy per token with no instance dominating both — cost and energy are complementary but separate optimization targets — measurement — https://doi.org/10.1145/3809481.3816482

- Grade: A- (controlled measurement)
- Bucket: serving. The cost-energy decomposition documented: optimizing for cloud cost does not optimize for energy and vice versa because instance pricing and silicon efficiency are independent variables — green deployment and cheap deployment are different procurement decisions. Efficiency optimization is multi-objective. Cost minimization is not energy minimization.
