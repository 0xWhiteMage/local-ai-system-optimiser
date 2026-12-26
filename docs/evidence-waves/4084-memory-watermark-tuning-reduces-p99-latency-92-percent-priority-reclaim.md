# Wave: entry 4084 (2026-12-26)

## 4084. priority memory reclaim with adaptive watermark configuration reduces p99 latency 92.3 percent and improves throughput 4.75x: watermark tuning directly controls tail latency for colocated services — measurement — https://doi.org/10.1109/icpads60453.2023.00327

- Grade: A (peer-reviewed measurement)
- Bucket: linux-memory. The watermark leverage quantified: reclaim timing and priority determine whether latency-critical services stall making watermarks a first-order tail latency control — memory watermarks are latency knobs. Reclaim timing is performance. Watermark position determines who stalls.
