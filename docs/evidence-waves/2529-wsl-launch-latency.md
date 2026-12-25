# Wave: entry 2529 (2026-12-25)

## 2529. wsl2 gpu overhead concentrated in sequential launch latency: small kernel submission patterns up to 10x slower — long running kernels within 1 percent — vendor measurement — https://developer.nvidia.com/blog/leveling-up-cuda-performance-on-wsl2-with-new-enhancements
- Grade: A- (vendor measurement)
- Bucket: hardware. The wsl penalty decomposition: serialization through vmbus costs launch latency, invisible in long kernels but severe in small-submission workloads. Decode's launch-dense structure (batch-1 decode is dispatch-bound per earlier evidence) makes wsl costly exactly for inference's worst case. Virtualization penalties are workload-shape-dependent — mechanism for the platform-cost evidence.
