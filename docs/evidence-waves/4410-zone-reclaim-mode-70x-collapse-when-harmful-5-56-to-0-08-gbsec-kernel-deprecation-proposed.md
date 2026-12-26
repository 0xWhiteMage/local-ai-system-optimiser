# Wave: entry 4410 (2026-12-26)

## 4410. zone reclaim mode causes 70x throughput collapse from 5.56 to 0.08 gbsec when direct reclaim cost exceeds remote latency with kernel deprecation now proposed — measurement — https://lpc.events/event/19/contributions/2142/attachments/1813/3894/deprecating%20zone_reclaim_mode.pdf

- Grade: A (kernel maintainer measurement, LPC)
- Bucket: linux-memory. The zone reclaim collapse quantified: local reclaim costs 70x when beneficial conditions absent making zone_reclaim_mode a footgun being deprecated upstream — zone reclaim is harmful. Kernel deprecating. 70x collapse measured.
