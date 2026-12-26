# Wave: entry 3601 (2026-12-26)

## 3601. quantization sensitivity varies across individual kv channels with outlier channels degrading sharply at low bits while subnormal channels stay stable: uniform bit allocation wastes precision where it is not needed — measurement — https://proceedings.iclr.cc/paper_files/paper/2026/file/55f5aa8d997a8071d0651e0009ec49a2-Paper-Conference.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: quantization. The channel-heterogeneity documented: kv precision requirements are non-uniform at channel granularity — uniform quantization over-protects insensitive channels and under-protects outliers. Mixed precision must be channel-aware not just layer-aware. Compression effectiveness is limited by the worst channel not the average.
