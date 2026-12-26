# Wave: entry 3067 (2026-12-26)

## 3067. zram compression algorithms trade speed for ratio measurably: lz4 fastest at 1245 tps with 2.07 ratio while zstd level 3 achieves 2.38 ratio at 9 percent less throughput and 34 percent more cpu — controlled database measurement — https://repository.kpi.kharkov.ua/handle/KhPI-Press/101777

- Grade: B+ (controlled measurement)
- Bucket: linux-memory. The compression-knob economics quantified: ratio and speed trade directly with no dominant algorithm — the correct choice depends on whether the host is cpu-constrained or memory-constrained. Replicates the no-universal-answer pattern in compression configuration. Validates read-only zram advisory: tuning direction depends on which resource is scarcer on the specific machine.
