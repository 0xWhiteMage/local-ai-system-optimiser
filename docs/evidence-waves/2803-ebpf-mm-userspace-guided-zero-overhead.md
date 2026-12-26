# Wave: entry 2803 (2026-12-26)

## 2803. ebpf userspace-guided memory management: profiles define per-region hugepage benefit, zero overhead on non-hinted faults — damon profiling feeds kernel hints — research implementation — https://arxiv.org/html/2409.11220

- Grade: B+ (systems research)
- Bucket: linux-memory. The hint-based architecture: applications know their access patterns better than the kernel can infer them — profile-guided memory management mirrors profile-guided compilation. The zero-overhead-when-unhinted design is the correct shape: policy costs nothing until evidence justifies it. Memory management is converging on measurement-driven per-application policy.
