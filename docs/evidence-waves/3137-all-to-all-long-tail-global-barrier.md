# Wave: entry 3137 (2026-12-26)

## 3137. all-to-all kernel runtimes show significant long-tail distributions across 21k profiled kernels: the synchronous global barrier is the cause, not the interconnect — measurement — https://doi.org/10.1145/3725536.3725539

- Grade: A (peer-reviewed measurement)
- Bucket: tensor-parallel. The barrier-tax mechanism confirmed: synchronous collectives cost the straggler latency every step — the mean is fine but every step pays the max. Asynchronous communication exists because the bottleneck is synchronization structure, not bandwidth. Replicates the synchronization-tax finding in the moe setting: distributed inference cost is dominated by waiting.
