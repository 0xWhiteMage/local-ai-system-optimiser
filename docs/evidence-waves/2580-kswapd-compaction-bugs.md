# Wave: entry 2580 (2026-12-25)

## 2580. kswapd compaction interaction bugs measurable in production: zone balance check mismatch prevents compaction daemon wakeups, kernel patches trade 49 percent direct reclaim reduction against efficiency loss — lkml measurement — https://lkml.rescloud.iu.edu/1703.1/01956.html
- Grade: B+ (kernel developer measurement)
- Bucket: memory-management. The reclaim subsystem correctness evidence: kernel memory management ships with interaction bugs between its own daemons, and fixes trade one cost against another — 49 percent less direct reclaim but efficiency drops 98 to 76 percent. No free improvement exists at this layer; every change is a trade. Supports the memory-management-conservatism posture.
