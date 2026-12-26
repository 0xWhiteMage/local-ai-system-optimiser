# Wave: entry 5373 (2026-12-26)

## 5373. one shot rdma allreduce runs 5-6x faster than nccl ring for small messages 17 versus 91 microseconds at 10kib making nccl defaults terrible for the latency critical next token path — controlled measurement 4 sparks — https://forums.developer.nvidia.com/t/glm-4-7-fp8-on-4x-dgx-spark

- Grade: B+ (controlled measurement, 256 calls median)
- Bucket: gb10. HIGH VALUE the small collective gap: tensor parallel decode latency is dominated by small allreduces where nccl ring is 5x suboptimal making collective selection first order for multi spark — measured.
