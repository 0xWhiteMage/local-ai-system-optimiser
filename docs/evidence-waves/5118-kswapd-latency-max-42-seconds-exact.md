# Wave: entry 5118 (2026-12-26)

## 5118. kswapd itself experiences latency up to 42 seconds under pressure making even background reclaim subject to severe stalls — measurement — https://lkml.iu.edu/hypermail/linux/kernel/1909.2/02666.html

- Grade: A- (kernel instrumentation measurement)
- Bucket: linux-memory. The kswapd stall discovery: background reclaim is not immune making memory pressure system-wide not just direct-reclaiming processes — measured.
