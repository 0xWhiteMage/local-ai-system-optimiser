# Wave: entry 3821 (2026-12-26)

## 3821. decode jitter persists even when schedulers plan zero over-budget iterations because prediction is structurally imperfect: medha plans none yet 1.4-4 percent of iterations still jitter — measurement — https://arxiv.org/abs/2611.18392

- Grade: B+ (controlled measurement)
- Bucket: serving. The jitter-arithmetic replication across a second system: jitters are correlated because host stalls delay entire batches and stall arrives in bursts — tail-calibrated scheduling eliminates most but not all because prediction of execution time is imperfect. Decode smoothness is a scheduling-residual problem. Some jitter is irreducible.
