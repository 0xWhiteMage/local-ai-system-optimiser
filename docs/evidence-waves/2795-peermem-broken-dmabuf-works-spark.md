# Wave: entry 2795 (2026-12-26)

## 2795. nvidia-peermem is broken on dgx spark aarch64 while dma-buf gpu direct works: legacy x86 path does not transfer — dmabuf 22-23 gb/s near-zero cpu versus safe mode 18-20 gb/s high cpu — operator documentation — https://github.com/ArgentAIOS/dgx-spark-cluster/blob/main/docs/04-gpu-direct-rdma.md

- Grade: B+ (operator measurement, reproducible)
- Bucket: gb10-cluster. The architecture migration lesson: x86 gpu-direct folklore actively misleads on aarch64 — the legacy kernel module path is broken on spark while the modern kernel-native path works. Correct configuration is worth 15-25 percent bandwidth and nearly all the cpu overhead. Platform-specific correct answers invalidate cross-architecture advice — verify the mechanism exists on your platform before copying the configuration.
