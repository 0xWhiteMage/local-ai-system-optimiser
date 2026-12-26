# Wave: entry 3864 (2026-12-26)

## 3864. colocated memory interference costs 7-15 percent slowdown at only 25 percent llc occupation and up to 25 percent at moderate bandwidth contention: shared memory resources degrade neighbors nonlinearly — measurement — https://doi.org/10.1145/2818950.2818965

- Grade: A- (controlled measurement)
- Bucket: linux-memory. The interference magnitude quantified: even modest resource sharing degrades co-running applications because llc capacity pollution maximizes damage at low occupation — inference workloads on shared hosts pay interference taxes regardless of cpu isolation. Memory system sharing is the residual contention channel. Isolation requires memory-system partitioning not just core allocation.
