# Wave: entry 1887 (2026-12-25)

## 1887. memory clock gates more than bandwidth: an l2-resident kernel with near-zero dram traffic runs 8.3x slower at the lowest memory clock — the memory-command path itself scales with emc — jetson measurement — https://arxiv.org/pdf/2606.16106v1
- Grade: A- (controlled measurement with readback verification)
- Bucket: gpu-power. The assumption that compute-bound kernels are immune to memory clocks is false: the fabric and command path scale with the memory clock, so even zero-bandwidth workloads slow several-fold at low memory frequencies. Memory-clock floor locking as a power measure taxes everything including pure compute — the strongest evidence yet for the memory-clock-locking prohibition being correct, with mechanism.
