# Wave: entry 2142 (2026-12-25)

## 2142. kernel page reclamation is skewed against user-perceivable latency: mobile measurement shows default reclaim ordering wrong for interactive workloads — os-level analysis — https://dl.acm.org/doi/10.1145/3607937
- Grade: A- (peer-reviewed os measurement)
- Bucket: memory-management. Even the kernel's reclaim victim selection measurably misaligned with latency: default ordering optimizes memory recovery not user experience. The os memory-management layer optimizes kernel-internal metrics — application-visible latency is a side effect. Reinforces reclaim-as-interference: the kernel's memory housekeeping is not aligned with inference latency goals by default.
