# Wave: entry 2566 (2026-12-25)

## 2566. cuda caching allocator fragmentation occurs when free space exists but cannot serve the request: documented mechanism — pytorch developer documentation — https://docs.pytorch.org/devlogs/eager/2026-06-01-cuda-caching-allocator/
- Grade: B+ (vendor developer documentation)
- Bucket: inference-architecture. Vendor documentation of the fragmentation mechanism: technically enough free memory but allocation fails — block size class segregation means memory exists in unusable shapes. Explains the invisible oom pattern in serving: memory charts show free space while allocations fail. Supports the memory-capacity-measurement evidence.
