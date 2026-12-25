# Wave: entry 2091 (2026-12-25)

## 2091. attention kernel cache hit rates collapse to 12 percent l1 and 2 percent l2: memory access patterns fundamentally inefficient — worsen with batch — gpu bottleneck analysis — https://upcommons.upc.edu/server/api/core/bitstreams/82e2be60-b600-4fa1-90ff-08d66f1cac7a/content
- Grade: A- (controlled kernel-level analysis)
- Bucket: gpu-compute. Why attention is memory-bound at the hardware level: caches barely function — access patterns are streaming with no reuse, so the memory hierarchy is a passthrough. Arithmetic intensity stays flat with batch (unlike matmul) meaning batching cannot rescue attention. Engine-level kernel design is the only fix — hardware counters confirm the os has nothing to offer here.
