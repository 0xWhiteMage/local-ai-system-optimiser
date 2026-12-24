# Wave: entry 1712 (2026-12-24)

## 1712. file page reclaim is an order of magnitude faster than anonymous reclaim because zram compression is costly — production fleet telemetry analysis — https://doi.org/10.1145/3828523.3857058
- Grade: A- (peer-reviewed production-scale)
- Bucket: memory-management. Why reclaim balance matters: anonymous reclaim costs compression while most file pages are clean drops. Retaining file cache is retaining a cheap-reclaim reserve — memory pressure response time depends on the reclaim mix, not just totals. Explains the zram-loop disaster mechanism and why MemAvailable can look fine while allocation latency spikes.
