# Wave: entry 4372 (2026-12-26)

## 4372. zone_reclaim_mode causes 70x throughput collapse from 5.56 to 0.08 gb/s when direct reclaim cost exceeds remote access latency: local-first aggressive reclaim is catastrophically harmful for mixed workloads — measurement — https://lpc.events/event/19/contributions/2142/attachments/1813/3894/deprecating%20zone_reclaim_mode.pdf

- Grade: B+ (kernel maintainer measurement, LPC)
- Bucket: numa. The zone reclaim hazard quantified: aggressive local reclaim is 70x worse than remote access making reclaim-versus-remote arithmetic decisive — local is catastrophic. Remote is cheap. NUMA policy inversion again.
