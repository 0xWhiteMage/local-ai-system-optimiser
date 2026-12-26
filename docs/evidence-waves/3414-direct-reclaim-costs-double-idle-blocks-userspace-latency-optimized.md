# Wave: entry 3414 (2026-12-26)

## 3414. direct reclaim costs 7 microseconds per page versus 3.5 for idle background reclaim and blocks userspace while running: the latency-critical path uses the least efficient mechanism — measurement — https://pages.cs.wisc.edu/~markm/papers/dissertation.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The reclaim inversion documented: direct reclaim stops as soon as the allocation is satisfied making it per-page expensive yet latency-critical — the kernel spends more per page exactly when the application is waiting. Background headroom is the only escape: validate watermark-headroom design once more.
