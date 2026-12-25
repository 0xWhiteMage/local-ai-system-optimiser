# Wave: entry 1942 (2026-12-25)

## 1942. eight identical gb10 units split into two memory bandwidth tiers: 262-263 gb/s versus lower tier on same kernel, driver, firmware, clocks — unit-to-unit variance is real and config-independent — 8-unit fleet diagnosis — https://petronellatech.com/blog/dgx-spark-shutdown-under-load-our-8-unit-gb10-diagnosis/
- Grade: A (target hardware, 8-unit controlled fleet measurement)
- Bucket: gb10-platform. Hardware variance measured on target hardware: decode throughput tiers (89-90 vs 84-87 tok/s) trace to memory bandwidth differences across nominally identical units with bit-identical software. Cross-unit benchmarking on gb10 carries a hardware lottery — a few percent bandwidth difference decides tier. Any single-unit measurement generalizes poorly; fleet operators need per-unit calibration. Also documents the shutdown-under-load failure mode with full forensic instrumentation.
