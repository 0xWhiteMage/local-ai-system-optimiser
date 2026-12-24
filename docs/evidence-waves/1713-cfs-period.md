# Wave: entry 1713 (2026-12-24)

## 1713. cfs bandwidth throttling worsens sharply at smaller quota periods: 10ms period throttles 49 percent of periods and 18.6 percent of execution time versus 6.8 percent at 100ms — measured scheduler analysis — https://doi.org/10.1109/sbac-pad55451.2022.00044
- Grade: A- (controlled measurement)
- Bucket: scheduler. The CFS-throttle detection's mechanism quantified further: the throttle fraction is period-dependent — container runtimes that shrink the quota period for finer control multiply throttling 7x. Burst-shaped workloads (inference prefill) pay disproportionately because the quota accounting cannot borrow across periods. Configuration detail, not just quota presence, determines the damage.
