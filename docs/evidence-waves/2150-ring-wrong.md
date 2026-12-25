# Wave: entry 2150 (2026-12-25)

## 2150. ring allreduce wrong for inference-sized messages: 2n-2 synchronization stages dominate small messages — single-shot allreduce wins despite more bandwidth — nvidia measurement — https://developer.nvidia.com/blog/optimizing-for-low-latency-communication-in-inference-workloads-with-jax-and-xla/
- Grade: A- (vendor measurement)
- Bucket: distributed-inference. The collective-algorithm mismatch documented by the vendor: bandwidth-optimal algorithms are latency-worst at inference message sizes (~30kb). 23 percent of decode latency in collectives that could be algorithmically halved. Another software-artifact-masquerading-as-hardware-limit: nccl defaults target training-shaped traffic, inference needs latency-optimal protocols.
