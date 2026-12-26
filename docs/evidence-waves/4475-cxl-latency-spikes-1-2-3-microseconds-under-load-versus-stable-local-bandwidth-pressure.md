# Wave: entry 4475 (2026-12-26)

## 4475. cxl memory latency spikes to 1.2-3 microseconds under bandwidth pressure versus stable local-numa at 90-95 percent utilization making cxl unsuitable for latency-critical inference — measurement — https://dl.acm.org/doi/pdf/10.1145/3676641.3715987

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The cxl load instability documented: latency degrades 60ns minimum at 50-86 percent bandwidth while local memory stays flat making cxl capacity-only not performance memory — cxl unstable under load. Latency spikes 3-10x. Capacity tier only.
