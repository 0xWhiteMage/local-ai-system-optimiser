# Wave: entry 4703 (2026-12-26)

## 4703. page zeroing consumes up to 40 percent of page fault time while os memory management reaches one third of total execution time on 128-core systems making kernel allocation paths a dominant scalable cost — measurement — http://dl.acm.org/doi/10.1145/2492408.2492414

- Grade: B+ (controlled measurement)
- Bucket: linux-memory. The zeroing tax: security-driven page zeroing is inherent kernel cost reaching 40 percent of fault handling making allocation-heavy workloads kernel-bound — zeroing 40 percent. inherent. os-bound.
