# Wave: entry 9828 (2026-12-26)

## 9828. Nitsum multi-tenant serving measurement on real traces: treating tensor parallelism as a first-class runtime control surface rather than a static deployment choice improves SLO-compliant goodput up to 5.3x over state of the art — existing systems optimize request-level controls while keeping execution configuration static, which limits adaptation exactly when workload mix, request lengths, and load intensity vary over time. The parallelism degree baked in at deployment is a bet about the workload that the workload violates continuously: the correct TP level is a function of current contention, not of the model or hardware alone. Static deployment configuration forfeits the largest single lever measured here. Configuration-as-deployment-constant is the dominant hidden cost in tiered-SLO serving. https://arxiv.org/abs/2605.05467

- Grade: A-
- Bucket: measurement-validity
