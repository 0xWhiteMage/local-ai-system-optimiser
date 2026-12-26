# Wave: entry 3041 (2026-12-26)

## 3041. small-batch vlm inference issues 3268 kernel launches per token with elementwise kernels dominating count but minimal compute: fusion plus cuda graphs yield 11x speedup — measurement — https://doi.org/10.1109/aicas69579.2026.11761609

- Grade: A- (peer-reviewed measurement)
- Bucket: decode-physics. The launch-overhead extremum measured: at thousands of launches per token, host-side dispatch is the entire bottleneck — compute is negligible. The 11x fusion-graph speedup is the largest documented launch-tax recovery. Replicates across accelerators that small-batch inference on poorly-fused stacks is a launch-rate problem, and the fix is engine-side, not os-side.
