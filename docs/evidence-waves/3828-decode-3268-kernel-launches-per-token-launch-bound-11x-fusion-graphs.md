# Wave: entry 3828 (2026-12-26)

## 3828. small-batch decode executes 3,268 kernel launches per token with elementwise kernels dominating call count: operator fusion plus cuda graphs deliver 11x throughput — measurement — https://doi.org/10.1109/aicas69579.2026.11761609

- Grade: A- (peer-reviewed measurement)
- Bucket: serving. The launch-bound ceiling quantified: batch-1 decode is bottlenecked by launch overhead not computation — kernel fusion and graph capture are the largest single-machine decode lever documented. The fix is engine-side not system-side. Confirms decode optimization is partly host-cpu dispatch.
