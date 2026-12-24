# Wave: entry 1725 (2026-12-24)

## 1725. cuda context creation alone raises sm clocks from idle 210 to 2520 mhz and adds 27-67w before any work runs: cross-architecture parking tax measured on h100 a100 l40s b200 — https://arxiv.org/html/2605.23918
- Grade: A- (systematic cross-architecture measurement)
- Bucket: gpu-power. The idle-power cost of merely loading a model quantified across four generations: context creation itself — not weights, not inference — jumps clocks off the floor and burns 5-19% of TDP. Explains the mechanism behind the frequency-retention finding: the driver raises clocks on context creation and holds them. Idle serving fleets pay a configuration-induced tax proportional to how many contexts exist, not how much work they do.
