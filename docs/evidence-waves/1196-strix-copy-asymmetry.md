# Wave: entry 1196 (2026-12-24)

## 1196. strix halo copy bandwidth asymmetric: cpu-to-gpu high but reverse direction lower; fine-grained zero-copy works — chips and cheese analysis — https://chipsandcheese.com/p/strix-halos-memory-subsystem-tackling
- Grade: B+ (performance-counter instrumented microarchitecture analysis)
- Bucket: unified-memory. Strix Halo's copy-path asymmetry: CPU-to-GPU copies achieve high bandwidth but the reverse direction is lower, with performance counters showing copy traffic partially bypasses DRAM through on-chip paths. Fine-grained zero-copy buffer sharing works with latencies in line with direct access — offload direction matters for transfer-time predictions on unified memory.
