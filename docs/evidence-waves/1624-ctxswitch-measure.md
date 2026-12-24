# Wave: entry 1624 (2026-12-24)

## 1624. context switch measurement itself is fragile: direct overhead is constant but total cost varies with cache state, tlb invalidation, and measurement environment — arm platform analysis — https://www.usenix.org/legacy/events/expcs07/papers/3-david.pdf
- Grade: B+ (peer-reviewed measurement)
- Bucket: measurement. Even measuring a context switch correctly requires controlling cache state, TLB state, and write buffers — naive measurements capture artifacts. Microbenchmark numbers for OS primitives are environment-dependent by an order of magnitude: citation of any fixed microsecond cost without methodology is meaningless.
