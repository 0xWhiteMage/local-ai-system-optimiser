# Wave: entry 3210 (2026-12-26)

## 3210. sharing a core between latency-critical and analytical workloads under the fair scheduler grows oltp p99 latency 5.4-7.6x: cpu isolation is a first-order tail determinant — measurement — https://doi.org/10.61784/adsj4046

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-scheduler. The core-sharing tail cost quantified: colocating batch work with interactive work on the same cores multiplies tail latency even when total cpu is sufficient — the damage is in the wakeup and cache interference, not the time share. Inference serving colocated with batch jobs inherits this penalty structurally. Placement separation is worth more than any tuning.
