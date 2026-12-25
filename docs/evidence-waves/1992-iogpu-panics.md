# Wave: entry 1992 (2026-12-25)

## 1992. mlx kernel panics multiply-confirmed as apple iogpu kext bugs: 9 panics in 6 days, reference-count underflow and group-memory race — triggered reliably by large-model inference memory pressure — vendor-adjacent bug reports — https://github.com/ml-explore/mlx/issues/3346
- Grade: A- (reproduced kernel-level failures with panic logs)
- Bucket: apple-platform. The kernel-panic evidence escalated: distinct iogpu.kext bugs (refcount underflow, race in group memory tracking) reproducible within minutes-to-hours of large-model inference on m3 ultra, worse with multiple mlx processes. This is an apple kernel defect triggered by legitimate memory pressure — users cannot fix it in software, only avoid the pressure regime. Hard validation of the macgpu headroom design: the margin is not paranoia, it is the difference between serving and kernel panic. The panic has no userspace warning sign — memoryPressure reported false in the earlier incident.
