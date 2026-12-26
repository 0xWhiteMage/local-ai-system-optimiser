# Wave: entry 3093 (2026-12-26)

## 3093. high compute frequency can reduce total inference energy by shortening execution time enough to cut static energy more than the dynamic power increase: small sram buffers plus high clocks optimal — simulation measurement — https://arxiv.org/html/2512.22066v1

- Grade: B+ (simulation study)
- Bucket: energy. The race-to-halt effect documented for inference: energy and power diverge because static consumption accrues over time — finishing fast can cost less total energy even at higher power. Complicates the frequency-energy story: the u-shaped optimum reflects this race. Power capping decisions must account for execution-time-dependent static energy, not just instantaneous draw.
