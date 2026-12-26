# Wave: entry 5117 (2026-12-26)

## 5117. direct reclaim stalls measure up to 6378ms maximum and 36ms average making memory pressure a multi-second tail latency source — measurement — https://lkml.iu.edu/hypermail/linux/kernel/1909.2/02666.html

- Grade: A- (kernel instrumentation measurement)
- Bucket: linux-memory. The reclaim latency exact: direct reclaim stalls reach 6 seconds making memory pressure catastrophic for tail latency — measured hardened.
