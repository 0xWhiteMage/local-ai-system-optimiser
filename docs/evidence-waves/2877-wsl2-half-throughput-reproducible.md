# Wave: entry 2877 (2026-12-26)

## 2877. wsl2 inference 48 percent slower than native linux with 0.10 standard deviation: machine wins compute bandwidth and cpu yet delivers half throughput — reproducible hard ceiling not noise — production measurement — https://paraloncloud.com/resources/faster-card-half-the-speed

- Grade: B+ (production measurement)
- Bucket: virtualization. The virtualization tax at its most reproducible: bandwidth utilization collapses from 62 to 31 percent through the wsl2 boundary while raw bandwidth benchmarks pass — the translation layer taxes sustained access patterns not peak capability. Virtualized gpu inference carries a structural decode cost that hardware quality cannot offset: the faster card loses to the native one.
