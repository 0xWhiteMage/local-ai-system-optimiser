# Wave: entry 2480 (2026-12-25)

## 2480. h200 roofline ridge at 206 flops per byte: decode kernels below threshold wait on memory — tensor cores idle over 88 percent across attention architectures — measurement — https://arxiv.org/html/2605.11999v1
- Grade: A- (controlled measurement)
- Bucket: inference-architecture. The decode-memory-bound evidence replicated with roofline formalization on current hardware: compute capability is structurally irrelevant in decode — kernels wait on memory below the ridge. Replication of the tensor-core-idle and bandwidth-bound evidence with architectural mechanism on the h200. Decode optimization is memory optimization, full stop.
