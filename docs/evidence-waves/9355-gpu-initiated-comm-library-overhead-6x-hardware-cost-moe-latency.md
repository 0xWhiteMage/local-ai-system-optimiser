# Wave: entry 9355 (2026-12-26)

## 9355. GPU-initiated communication library overhead dwarfs hardware cost: a minimal GPU path issues an RDMA operation in 0.7us and completes in 4.0us, but production libraries add up to 4.6us of issue time through queue management, memory ordering, and completion scope — for latency-critical MoE expert communication, library software not interconnect hardware dominates latency. https://arxiv.org/abs/2610.01380

- Grade: A
- Bucket: parallelism
