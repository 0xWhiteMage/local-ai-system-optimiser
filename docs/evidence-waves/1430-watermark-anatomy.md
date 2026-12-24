# Wave: entry 1430 (2026-12-24)

## 1430. reclaim regimes mapped: the low-high watermark gap defines how much work kswapd does per wakeup — the tunable is batch size not willingness — anatomy analysis — https://blog.lbenicio.dev/post/2026/02/28/reclaim-under-pressure-watermarks-kswapd-and-the-anatomy-of-linux-memory-reclamation/
- Grade: B+ (kernel mechanism analysis)
- Bucket: memory-reclaim. Watermark anatomy clarified: the three watermarks partition memory state into four regimes with deliberately different behavior — the low/high gap controls kswapd's batch size per wakeup, min controls when threads pay reclaim synchronously. Watermark tuning is shaping WHEN and HOW MUCH reclaim happens, not whether — corroborating the direct-reclaim tail-latency evidence.
