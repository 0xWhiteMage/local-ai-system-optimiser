# Wave: entry 3912 (2026-12-26)

## 3912. mmap-based on-device inference bottleneck is dram capacity to keep model pages resident not the io interface: eviction causes repeated major faults degrading latency — measurement — https://doi.org/10.1109/icaiic68212.2026.11454159

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The mmap inference truth confirmed with kernel tracing: model loading through mmap defers everything to page faults so performance depends on keeping weights resident in page cache — memory capacity is the inference performance variable. Eviction is a performance cliff not a graceful degradation. Model residency is the constraint.
