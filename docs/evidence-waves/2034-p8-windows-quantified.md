# Wave: entry 2034 (2026-12-25)

## 2034. windows multi-gpu p8 trap quantified again: decode 7 tok/s at driver-default clocks, 108.7 with memory locked — 15x recovery — controlled measurement — https://github.com/unslothai/unsloth/issues/22281
- Grade: A- (controlled measurement)
- Bucket: gpu-clocks. The p8 memory-clock trap replicated with the full ladder: core lock alone barely helps (7 to 15), memory lock is the decode fix (108.7) — because decode is memory-clock-gated. The mechanism: per-gpu burstiness in pipelined multi-gpu decode never triggers the driver's upclock logic. Windows-specific (wddm), but the underlying driver behavior — utilization-based clocking blind to bursty synchronous workloads — is the same class as the amd fclk droop. Power management built for throughput workloads mismanages latency-bound ones.
