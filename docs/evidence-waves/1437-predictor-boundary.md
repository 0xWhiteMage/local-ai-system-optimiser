# Wave: entry 1437 (2026-12-24)

## 1437. predictive autoscaling has a boundary condition: the same predictor that helps bursty traffic hurts regular periodic workloads by 14.55 percent — honest negative result — https://doi.org/10.61784/jcsee4150
- Grade: A- (controlled evaluation with explicit negative result)
- Bucket: serving-economics. Rare honest boundary documentation: the confidence-aware autoscaler reduces violations 11-18% on bursty traffic but INCREASES violations 14.55% on regular periodic workloads while using fewer replicas — prediction machinery misfires when the workload is already predictable. Every optimization has its anti-domain; papers that document theirs are the ones to trust.
