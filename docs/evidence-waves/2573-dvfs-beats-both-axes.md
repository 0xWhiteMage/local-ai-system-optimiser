# Wave: entry 2573 (2026-12-25)

## 2573. research dvfs governor beats schedutil on both power and tail latency simultaneously: power minus 3-12 percent with better p99 — the tradeoff is not fundamental — energy systems measurement — https://dl.acm.org/doi/10.1145/3679240.3734588
- Grade: A- (peer-reviewed measurement)
- Bucket: cpu-power. The latency power tradeoff shown to be a governess implementation artifact not a physics constraint: better governors win both axes. Schedutil's compromise is not pareto optimal — measurable improvements exist in both dimensions simultaneously. Validates that governor choice matters and the default is not optimal — but also that no shipping governor is the answer, keeping cpugov correctly experimental.
