# Wave: entry 1557 (2026-12-24)

## 1557. raising memory watermarks cut kswapd wakeups 8x and runtime 33 percent in measurement: watermark tuning is measurable and significant — tunable watermark measurement — https://lists.openwall.net/linux-kernel/2011/02/10/381
- Grade: B+ (controlled kernel measurement)
- Bucket: memory-pressure. Watermark tuning works measurably: raising low/high watermarks cut kswapd wakeups from 1809 to 228 and total runtime 503→337ms on the test workload — proactive reclaim in idle time beats reactive reclaim under load. The watermark position is a latency-prevention knob with real magnitude.
