# Wave: entry 1848 (2026-12-25)

## 1848. flashattention-2 is slower than torch sdpa at batch-1 decode on h100: per-step attention work is too small for fa2s launch overhead and kernel selection — attention kernel choice is not the binding constraint — controlled matrix — https://arxiv.org/abs/2605.30571
- Grade: A- (controlled measurement)
- Bucket: engine-compatibility. Counterintuitive negative result with mechanism: fa2 is optimized for prefill compute throughput, and at batch-1 decode the kv touched per step is small enough that launch overhead dominates the gain. Kernel selection is phase-dependent at the level of individual attention implementations — the 'fastest kernel' is a workload-regime property even within one gpu one model. cuda graphs buying 1.43x in the same matrix because launch overhead IS the batch-1 binding constraint.
