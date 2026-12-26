# Wave: entry 2865 (2026-12-26)

## 2865. the cost of expertise measured: expert mlp latency scales linearly with intermediate size 0.77 to 6.35ms, fixed launch overhead dominates at small batch — isolated fusedmoe measurement — https://doi.org/10.1145/3805621.3807659

- Grade: A- (peer-reviewed measurement)
- Bucket: serving-moe. The expert-cost decomposition isolated: width costs linearly, launch overhead dominates below saturation, and routing permutation is measurable separately. Moe architecture choices are latency choices with predictable scaling — expert width is the primary decode-latency determinant. Design-space navigation requires measuring the fused path, not the theoretical flops.
