# Wave: entry 3536 (2026-12-26)

## 3536. model loading accounts for 92 percent of startup latency while using only 5 of 28 gb-s nvme throughput and zero gpu: storage bandwidth utilization is 18 percent because access patterns not device limits dominate — measurement — https://arxiv.org/pdf/2505.23072

- Grade: B+ (controlled measurement)
- Bucket: engines. The model-loading io inefficiency quantified at scale: page-cache overhead driver dma pinning and tensor-sharding copies throttle loading far below device capability — the loading path is kernel-and-framework-bound not io-bound. Replicates the mmap loader utilization finding with mechanism decomposition. Loading optimization is software not hardware.
