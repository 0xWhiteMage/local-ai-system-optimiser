# Wave: entry 5557 (2026-12-26)

## 5557. gpu kernels touching 64-512 mib leave the cpu 31-63 percent slower on its next memory pass because shared cache state is evicted recovering only after a full cpu traversal making cpu gpu cache transfer cost real on unified memory — controlled measurement — https://arxiv.org/abs/2606.27098

- Grade: A- (controlled measurement)
- Bucket: macgpu. interference-evidence. The cache handoff tax exact: alternating cpu gpu work pays cache reestablishment cost on apple silicon making interleaved host gpu patterns expensive — measured. unified memory sharing cost replicated at cache level.
