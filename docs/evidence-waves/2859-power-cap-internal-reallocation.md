# Wave: entry 2859 (2026-12-26)

## 2859. non-core memory power comes out of the compute-rail budget: firmware slashes sm frequency 17.8-25.9 percent under caps — the cap reallocates power internally rather than saving proportionally — wattdelta measurement — https://arxiv.org/abs/2612.14635

- Grade: A- (measurement)
- Bucket: power-energy. The cap mechanism exposed: power capping does not reduce power uniformly — memory power is inflexible so the entire reduction lands on compute clocks. The frequency cost of a cap is amplified relative to naive expectations: a small cap cut means a large sm frequency cut. Power-cap latency effects are nonlinear because the reallocation arithmetic is nonlinear.
