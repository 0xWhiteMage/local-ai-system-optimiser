# Wave: entry 3641 (2026-12-26)

## 3641. the physics floor for allreduce on gb200 is 1.4 microseconds from l2 round-trip and remote-store costs: stock collectives cost multiples of this bound with synchronization dominating small messages — measurement — https://arxiv.org/abs/2607.16100

- Grade: B+ (controlled measurement)
- Bucket: distributed. The collective-latency floor formalized and measured: the speed-of-light bound is architectural not implementation — the gap between stock and sol is pure overhead. Small decode messages hit worst overhead ratios. Provides the target for evaluating collective implementations.
