# Wave: entry 1162 (2026-12-24)

## 1162. throughput saturation originates in decode attention kernels: arithmetic intensity stays constant as context grows — SLIM — https://arxiv.org/abs/2607.29575
- Grade: A (peer-reviewed, hardware-profiling characterization)
- Bucket: batching-saturation. Hardware profiling shows batch-scaling throughput plateaus originate in decode attention kernels — their nearly constant arithmetic intensity as active-context lengths grow drives DRAM bandwidth saturation while compute stays far below the hardware limit. The mechanism-level explanation of why bigger batches stop helping: attention is bandwidth-bound per sequence regardless of batch.
