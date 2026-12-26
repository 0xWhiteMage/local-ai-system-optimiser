# Wave: entry 4349 (2026-12-26)

## 4349. raising watermark thresholds eliminates direct reclaim entirely cutting execution time 503 to 337ms and kswapd wakeups 1809 to 228: proactive watermark tuning converts synchronous stalls into background reclaim — measurement — https://lists.openwall.net/linux-kernel/2011/02/10/381

- Grade: C+ (kernel mailing list measurement)
- Bucket: linux-memory. The watermark tuning evidence: higher watermarks eliminate direct-reclaim stalls making reclaim timing controllable — watermarks work. Direct reclaim avoidable. Tuning is real but old and narrow.
