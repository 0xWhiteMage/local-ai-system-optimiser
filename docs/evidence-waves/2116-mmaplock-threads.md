# Wave: entry 2116 (2026-12-25)

## 2116. threads share one mmap_lock — processes do not: worker threads wait 17x longer per acquisition and accumulate 40x total wait — processes 1.85x faster for file-heavy workloads — bpftrace measurement — https://github.com/platformatic/node-worker-mmap-lock-contention
- Grade: A- (kernel-instrumented measurement)
- Bucket: memory-management. The concurrency-architecture performance consequence measured with kernel tracing: any malloc-heavy multi-threaded service pays mmap_lock contention that processes escape. Arena growth triggers the lock even below the mmap threshold. Inference servers threading across many workers hit this; process-per-instance architectures dodge it structurally.
