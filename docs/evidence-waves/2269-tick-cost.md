# Wave: entry 2269 (2026-12-25)

## 2269. timer interrupt overhead 0.5-1.5 percent at 1000hz linear in tick rate: amplified for parallel jobs where one late thread holds all peers — measurement — https://doi.org/10.1145/1281700.1281704
- Grade: A- (controlled measurement)
- Bucket: kernel-config. The tick-cost magnitude quantified: modest for serial workloads but amplified in synchronized parallel computations — exactly the tensor-parallel inference shape. Lockstep parallel work converts small per-core noise into full-system stalls. Explains part of why tp jobs show noise sensitivity disproportionate to the nominal overhead.
