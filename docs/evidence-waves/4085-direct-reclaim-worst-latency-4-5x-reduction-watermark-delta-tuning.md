# Wave: entry 4085 (2026-12-26)

## 4085. increasing watermark deltas eliminates direct reclaim entirely reducing worst-case page allocation latency from 223 to 50 microseconds: kernel defaults force applications into synchronous reclaim — measurement — https://lists.openwall.net/linux-kernel/2011/02/10/381

- Grade: B+ (kernel developer measurement)
- Bucket: linux-memory. The direct reclaim latency tax measured: default watermarks push applications into synchronous memory reclaim adding hundreds of microseconds to allocation making watermark headroom a latency protection mechanism — direct reclaim is an allocation stall. Memory headroom is tail latency insurance. Kswapd proactivity prevents sync stalls.
