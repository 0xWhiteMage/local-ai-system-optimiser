# Wave: entry 5651 (2026-12-26)

## 5651. nccl silently falls back to socket transport when containers lack infiniband device passthrough cutting multi node gb10 decode from 25.1 to 9.8 tokens per second with no warning making transport verification mandatory for distributed inference — production measurement — https://forums.developer.nvidia.com/t/glm-4-7-fp8-on-4x-dgx-spark-via-sglang-2-5x-speedup-8-2-25-tok-s-just-by-enabling-rdma/373675

- Grade: B+ (production measurement)
- Bucket: distributed-evidence. The silent transport fallback: nccl degrades to sockets without warning in containers making multi node inference silently half speed — production measured. directly relevant to any future multi spark clustering detection.
