# Wave: entry 1211 (2026-12-24)

## 1211. kernel-managed expert tiering: cache admission raises throughput 5.3x over shipped nocache policy; end-to-end decode 1.10x — MoE tiering study — https://arxiv.org/abs/2608.12103
- Grade: A- (controlled, production-engine validation on GH200)
- Bucket: memory-tiering. For trillion-parameter MoE inference: the production engine's shipped F_NOCACHE policy forces device traffic every pass at 13.1 GB/s; enabling page-cache admission reaches 68.9 GB/s — a 5.3x improvement in the same reader — translating to 1.10x end-to-end decode. OS-level cache policy decisions embedded in engine defaults can cost multiples of achievable performance.
