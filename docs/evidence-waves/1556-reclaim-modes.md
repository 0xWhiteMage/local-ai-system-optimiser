# Wave: entry 1556 (2026-12-24)

## 1556. direct reclaim stalls allocations synchronously while dirty pages flush: kswapd exists to avoid it but is often too slow — reclaim architecture analysis — https://rausavar.github.io/pubs/liang_atc20.pdf
- Grade: A (peer-reviewed)
- Bucket: memory-pressure. The two reclaim modes have opposite failure shapes: direct reclaim stalls the allocating process synchronously (dirty flushes inline), while kswapd background reclaim is often too slow to prevent direct reclaim from triggering anyway. Watermark positioning determines which failure you get: low watermarks mean background-first with stall risk, high means continuous background pressure.
