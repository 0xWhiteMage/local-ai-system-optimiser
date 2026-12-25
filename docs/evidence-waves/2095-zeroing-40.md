# Wave: entry 2095 (2026-12-25)

## 2095. page zeroing consumes up to 40 percent of fault time: security-required clearing dominates soft-fault cost — hugepage allocation consistently hundreds of microseconds — datacenter measurement — https://pages.cs.wisc.edu/~markm/papers/dissertation.pdf
- Grade: A (kernel-instrumented measurement)
- Bucket: memory-management. The mechanism inside fault cost: zeroing pages for security is the dominant component — unavoidable but expensive, and worse on fragmented systems. Hugepage fault-in costs hundreds of microseconds each even in the best case. Explains memory population stalls at model load: the os is scrubbing memory, not just mapping it. Pre-faulting moves the cost but cannot eliminate it.
