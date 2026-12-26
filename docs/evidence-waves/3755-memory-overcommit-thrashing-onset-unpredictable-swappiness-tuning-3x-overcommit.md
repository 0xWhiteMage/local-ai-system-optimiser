# Wave: entry 3755 (2026-12-26)

## 3755. predicting how many containers can launch before thrashing is difficult but per-container swappiness tuning enables about 3x memory overcommit: overcommit safety requires workload-specific tuning — measurement — https://doi.org/10.1109/cloud.2017.33

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The overcommit unpredictability documented: thrashing onset is not predictable from static analysis because it depends on interacting working sets — no universal safe overcommit ratio exists. Swappiness tuning is effective precisely because it is workload-specific. Memory density is a tuning problem not a capacity calculation.
