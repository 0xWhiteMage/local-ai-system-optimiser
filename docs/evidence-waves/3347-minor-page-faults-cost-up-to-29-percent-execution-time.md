# Wave: entry 3347 (2026-12-26)

## 3347. lazy-allocation minor page faults impose overhead as high as 29 percent of execution time: each fault costs thousands of cycles and blocks the application — measurement — https://dl.acm.org/doi/full/10.1145/3547142

- Grade: A (peer-reviewed measurement)
- Bucket: linux-memory. The fault-path tax quantified: memory is not allocated when mmap returns — every first-touch pays kernel entry allocation and zeroing. Explains why inference first-token latency includes hidden memory costs and why pre-faulting model memory matters: the lazy-allocation design trades startup speed for runtime per-page overhead. Page zeroing alone reaches 40 percent of fault time.
