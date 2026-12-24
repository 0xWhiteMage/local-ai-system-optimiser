# Wave: entry 1575 (2026-12-24)

## 1575. zone_reclaim_mode collapses throughput 70x on mixed workloads: 5.56 gb/s with it off versus 0.08 gb/s with it on — meta production measurement — https://lpc.events/event/19/contributions/2142/attachments/1813/3894/deprecating%20zone_reclaim_mode.pdf
- Grade: A (production measurement by kernel maintainer, deprecation proposal)
- Bucket: numa. A NUMA knob with catastrophic downside: zone_reclaim_mode forces direct reclaim instead of remote allocation — on mixed anonymous+filecache workloads throughput collapses 5.56→0.08 GB/s because direct-reclaim cost dwarfs remote-access latency. Meta is formally proposing its deprecation: beneficial only for perfectly-sized latency-sensitive workloads, harmful for the common mixed case. NUMA-locality zeal is measurably worse than remote memory.
