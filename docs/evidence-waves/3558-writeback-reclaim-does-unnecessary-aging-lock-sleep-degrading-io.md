# Wave: entry 3558 (2026-12-26)

## 3558. linux memory management performs unnecessary aging lru-lock holding and blind writer sleeps during page reclaim and writeback: removing these non-essential operations reduces tail read latency and improves random-write throughput — measurement — https://doi.org/10.1109/iccd58817.2023.00078

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. Kernel writeback pathology documented: the reclaim path performs work unrelated to the urgent allocation — aging during emergency reclaim, holding lru locks unnecessarily, sleeping writers at fixed ratios regardless of device capability. Buffered io performance degradation is partly kernel self-inflicted overhead not physics.
