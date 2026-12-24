# Wave: entry 1662 (2026-12-24)

## 1662. nohz_full requires kernel compile-time options most distros lack: neither vanilla nor rt debian kernels ship the needed config — isolation is a kernel-build decision — low-latency measurement — https://link.springer.com/article/10.1007/s10922-022-09710-3
- Grade: B+ (peer-reviewed measurement)
- Bucket: os-noise. A practical blocker for isolation tuning: full tickless operation needs CONFIG_NO_HZ_FULL and CONFIG_RCU_NOCB_FULL at kernel compile time, and standard distro kernels — even real-time ones — do not enable them. Boot parameters alone cannot activate what the kernel build excludes. Distro kernel choice is a hidden variance dimension corroborating earlier findings, here with a concrete mechanism.
