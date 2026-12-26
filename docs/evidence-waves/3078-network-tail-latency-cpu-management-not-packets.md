# Wave: entry 3078 (2026-12-26)

## 3078. linux network tail latency root cause is cpu resource management not packet processing: scheduler misattribution and interrupt tuning inefficiency cost up to 5.3x — measurement — https://doi.org/10.1145/3789240.3829115

- Grade: A (peer-reviewed measurement)
- Bucket: linux-networking. The networking folklore corrected with measurements: decades of packet-processing optimization missed that the dominant cost is how cpus are managed for networking — scheduling, not the stack. Explains why network tuning guides disagree: they optimized the wrong layer. Inference serving latency includes a network component controlled by os scheduling decisions.
