# Wave: entry 4189 (2026-12-26)

## 4189. direct reclaim causes worst-case allocation latency of 223 microseconds but watermark tuning eliminates direct reclaim entirely reducing worst latency to 50 microseconds: memory watermark configuration directly controls tail latency — measurement — https://lists.openwall.net/linux-kernel/2011/02/10/381

- Grade: B+ (kernel practitioner measurement)
- Bucket: linux-memory. The watermark latency effect quantified: increasing watermark headroom eliminates direct reclaim reducing worst-case allocation latency 4.5x making watermark configuration a tail-latency lever — memory watermarks control tail latency. Direct reclaim is the stall. Headroom prevents it.
