# Wave: entry 9889 (2026-12-26)

## 9889. OAK scheduler analysis of multi-tenant GPU clusters with controlled failure injection: goodput-driven schedulers maximise instantaneous throughput but treat accumulated waiting time and restart cost as second-class signals — long-waiting jobs are repeatedly deferred, and the minutes of checkpoint loading paid after each interruption are not folded back into allocation decisions, so the scheduler optimizes a utility that excludes its own largest overhead. Measured goodput is a gross figure, not net: the productive fraction of a GPU-hour depends on interruption frequency and restart cost, both of which the allocation decision itself determines. Throughput-optimal allocation can be welfare-negative once restart accounting is included — effective capacity is a scheduling-invariant quantity only when restart costs are zero, which they never are in practice. Net-productivity accounting must be first-class in cluster scheduling. https://arxiv.org/abs/2609.19024

- Grade: A-
- Bucket: measurement-validity
