# Wave: entry 2943 (2026-12-26)

## 2943. gb10 cpu clusters have asymmetric memory bandwidth: cluster 1 exceeds 100 gb/s read while cluster 0 behaves like a strix halo ccx — x925 cores reach 38 gb/s single-core dram versus 26 for a725 — microarchitecture measurement — https://chipsandcheese.com/p/inside-nvidia-gb10s-memory-subsystem

- Grade: B+ (microarchitecture measurement)
- Bucket: gb10. The gb10 cpu is not homogeneous for memory work: which cluster and which core type runs cpu-side inference or serving threads changes achievable bandwidth by half. Thread placement on gb10 is a bandwidth allocation decision invisible to standard tooling — another dimension of the no-universal-configuration pattern specific to the target hardware. Validates read-only numa topology reporting.
