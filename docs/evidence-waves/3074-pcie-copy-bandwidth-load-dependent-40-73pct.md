# Wave: entry 3074 (2026-12-26)

## 3074. pinned host-to-vram copies achieve only 40 percent of practical pcie bandwidth on a busy system versus 62-73 percent quiet: host-memory contention degrades the offload path itself — measurement — https://github.com/hyukudan/tierstream

- Grade: C+ (controlled operator measurement)
- Bucket: storage-io. The offload-path sensitivity measured: pcie copy bandwidth is not a machine constant — it shares host memory bandwidth with everything else running. System quietness determines offload viability, another replication that colocation costs are memory-mediated. Offload benchmarks run on idle systems overestimate production offload speed by half.
