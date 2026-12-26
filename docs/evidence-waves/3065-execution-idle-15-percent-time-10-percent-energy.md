# Wave: entry 3065 (2026-12-26)

## 3065. execution-idle — gpu allocated with program resident but not executing — accounts for 15 percent of gpu time and 10 percent of energy on a 756-gpu production cluster: deep idle is cheap but parked-loaded is not — fleet measurement — https://arxiv.org/abs/2604.04745

- Grade: A (production fleet measurement)
- Bucket: energy. The allocation-energy taxonomy measured at scale: the cost hierarchy is not binary use-or-idle — keeping a program loaded on an idle gpu costs materially more than a truly idle gpu. Validates the consolidation finding: releasing gpu memory and unloading contexts is an energy action, not just a capacity action. Fleet efficiency depends on distinguishing idle states, not just utilization.
