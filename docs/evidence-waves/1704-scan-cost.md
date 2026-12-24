# Wave: entry 1704 (2026-12-24)

## 1704. autonuma scan overhead is structural: hinting faults slow local accesses too, misplaced pages take tens of seconds to detect; protection-key alternative runs 1.21-1.51x faster — autonuma_ext — https://arxiv.org/abs/2612.28865
- Grade: A- (peer-reviewed multi-machine measurement)
- Bucket: numa. The AutoNUMA harm mechanism quantified: the scan itself is the cost — it faults correct accesses along with misplaced ones, and detection latency means misplacement persists for tens of seconds. Corroborates the measured 86%-harm finding at the mechanism level: automatic NUMA migration pays a continuous tax for a sporadic benefit. Static correct placement beats dynamic correction on inference-shaped workloads.
