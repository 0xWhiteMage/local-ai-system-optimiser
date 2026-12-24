# Wave: entry 1314 (2026-12-24)

## 1314. direct reclaim avoidance measured: watermark tuning cuts worst-case page-allocation latency from 223 to 50 microseconds — kernel watermark discussion — https://lists.openwall.net/linux-kernel/2011/02/10/381
- Grade: B+ (controlled kernel measurement, upstream discussion)
- Bucket: memory-watermarks. Direct-reclaim latency cost measured: worst-case page allocation hits 223us when direct reclaim executes versus 50-75us with watermarks tuned to avoid it — direct reclaim is a worst-case latency event, not an average-case one. Watermark tuning trades memory headroom for tail-latency protection; the worst case, not the mean, is what latency-sensitive inference feels.
