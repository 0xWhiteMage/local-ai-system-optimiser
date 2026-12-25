# Wave: entry 2270 (2026-12-25)

## 2270. irq interference in do-nothing loops is an order of magnitude larger than context-switch accounting suggests: hardware interrupt-loop interaction unexplained — measurement — https://doi.org/10.1145/1281700.1281704
- Grade: B+ (measurement, unexplained phenomenon)
- Bucket: kernel-config. An honest anomaly in the os-noise literature: simple measurements of interrupt cost disagree with each other by 10x depending on loop structure — microbenchmarks of overhead are themselves fragile. Cautionary evidence for all microbenchmark-based tuning: the measurement artifact can exceed the effect. Consistent with the perf-overhead and benchmark-methodology lines.
