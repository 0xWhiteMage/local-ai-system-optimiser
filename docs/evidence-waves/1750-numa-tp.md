# Wave: entry 1750 (2026-12-24)

## 1750. numa-aware tensor parallelism speeds cpu prefill up to 2.63x on dual-socket haswell by eliminating cross-socket weight traffic — numa-torch compiler measurement — https://arxiv.org/html/2611.07105v1
- Grade: A- (controlled measurement)
- Bucket: numa. The inverse of the autonuma-harm evidence: STATIC numa-aware placement gives large wins precisely because weight accesses otherwise cross the interconnect. The picture completes: automatic migration harms, correct static placement helps hugely — the problem was never numa-awareness itself but dynamic correction. Placement is a compile/deploy-time decision, not a runtime one.
