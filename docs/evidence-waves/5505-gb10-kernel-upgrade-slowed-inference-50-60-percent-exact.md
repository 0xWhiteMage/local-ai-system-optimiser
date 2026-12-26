# Wave: entry 5505 (2026-12-26)

## 5505. upgrading to gb10 kernel 7.0.0-1019 caused 50-60 percent system wide inference slowdown plus 5x warmup times making kernel updates a major performance risk on the platform — reproducible user measurement — https://forums.developer.nvidia.com/t/upgrade-to-7-6-0-kernel-7-0-0-1019-nvidia-system-wide-slowdown-50-60/383926

- Grade: B (reproducible user measurement)
- Bucket: gb10. driver-evidence. The kernel regression replicated: gb10 kernel updates can halve inference making kernel version pinning critical and update timing deliberate — reproduced. driver tier hardened.
