# Wave: entry 3731 (2026-12-26)

## 3731. khugepaged blocks all access to a memory region during hugepage promotion while copying existing pages and zeroing new ones: asynchronous promotion is synchronous for the affected memory — measurement — https://usenix.org/system/files/atc20-zhu-weixi_0.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The promotion-blocking mechanism documented: khugepaged destroys existing mappings and blocks faults for the entire 2mb region during preparation — background promotion is foreground-blocking for whoever touches that memory. Thp asynchronous operation is synchronous at the granularity that matters. Promotion cost lands on application latency unpredictably.
