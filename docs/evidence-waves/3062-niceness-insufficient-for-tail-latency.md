# Wave: entry 3062 (2026-12-26)

## 3062. linux niceness cannot protect tail latency: measured 99th percentile latencies 10-1000x ideal with background daemons even at maximum normal priority — measurement — https://www.comp.nus.edu.sg/~lijl/papers/latency-socc14.pdf

- Grade: A (peer-reviewed measurement)
- Bucket: linux-scheduling. The priority-mechanism inadequacy documented: proportional-share scheduling means even maximum nice priority yields the cpu to background work — tail latency requires real-time scheduling or core isolation, not priorities. Validates the project not offering nice-level tuning: the mechanism measurably does not work for its purpose. Tail protection is structural, not parametric.
