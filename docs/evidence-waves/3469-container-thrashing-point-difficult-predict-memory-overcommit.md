# Wave: entry 3469 (2026-12-26)

## 3469. detailed measurements reveal it is difficult to predict how many additional containers can be launched before thrashing hurts performance: the memory overcommitment cliff resists capacity planning — measurement — https://doi.org/10.1109/cloud.2017.33

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The overcommit unpredictability documented: working set composition determines the cliff location but composition is invisible from outside — safe density cannot be computed a priori. Tuning per-container swappiness achieves 3x overcommit but per-container tuning is workload knowledge. Capacity margins are the only knowledge-free protection.
