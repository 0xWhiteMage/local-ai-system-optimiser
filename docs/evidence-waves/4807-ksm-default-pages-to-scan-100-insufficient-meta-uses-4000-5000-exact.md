# Wave: entry 4807 (2026-12-26)

## 4807. meta production found the default ksm pages_to_scan of 100 insufficient for any real workload requiring 4000-5000 for the instagram fleet making ksm default-configured useless — production documentation — https://lpc.events/event/17/contributions/1625/attachments/1320/2649/KSM.pdf

- Grade: A- (production documentation, Meta, LPC)
- Bucket: linux-memory. The ksm default uselessness: the shipped scan rate is 40-50x too slow for real workloads making ksm effectively disabled at defaults — default void. tuning mandatory. production-confirmed.
