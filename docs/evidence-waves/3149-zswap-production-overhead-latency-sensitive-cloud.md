# Wave: entry 3149 (2026-12-26)

## 3149. production zswap deployment reveals substantial overhead for latency-sensitive workloads: cloud operator documentation motivating hardware-accelerated compression — production measurement — https://dl.acm.org/doi/full/10.1145/3828523.3857053

- Grade: A (peer-reviewed production measurement)
- Bucket: linux-memory. The zswap latency cost confirmed in production fleet deployment: compression saves memory but the decompress-on-fault path lands directly on application critical paths. Validates zswap read-only posture: the memory-saving mechanism is real but its latency placement is workload-sensitive — exactly the experimental shape. Compression-offload hardware exists precisely because cpu-side compression is the bottleneck.
