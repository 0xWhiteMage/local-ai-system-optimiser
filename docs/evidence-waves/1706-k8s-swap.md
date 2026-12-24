# Wave: entry 1706 (2026-12-24)

## 1706. kubernetes swap tuning is workload-dependent: swappiness 90 proactively swaps anonymous memory causing io spikes, swappiness 0 still swaps under pressure — official deep dive — https://kubernetes.io/blog/2025/08/19/tuning-linux-swap-for-kubernetes-a-deep-dive/
- Grade: B+ (vendor-controlled measurement)
- Bucket: memory-management. Official documentation now confirms the no-universal-value finding: both extremes measured harmful in different dimensions, and swappiness=0 does not disable swapping. The correct value depends on whether the workload is io-latency-sensitive or file-cache-dependent — a workload property, not a machine property.
