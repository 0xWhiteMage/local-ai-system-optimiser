# Wave: entry 3459 (2026-12-26)

## 3459. percentage-of-memory dirty thresholds caused long pauses on huge-memory machines as gigabytes flushed at once: the kernel had to move to rate-based throttling because ratios do not scale — documentation — https://pages.cs.wisc.edu/~markm/papers/dissertation.pdf

- Grade: A (peer-reviewed documentation)
- Bucket: linux-memory. The dirty-ratio scaling failure documented: a percentage that is reasonable at 4gb is catastrophic at 1tb — static ratio tunables break exactly as memory grows. Rate-based control replaced ratio-based control because the unit was wrong. Another replication that memory configuration cannot be a single percentage across machine sizes.
