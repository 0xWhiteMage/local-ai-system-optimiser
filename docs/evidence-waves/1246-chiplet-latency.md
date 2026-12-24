# Wave: entry 1246 (2026-12-24)

## 1246. chiplet core-to-core latency diverges 10x on amd epyc: 24ns intra-chiplet versus 106ns cross-socket average; intel and arm uniform — vldb olap study — https://www.vldb.org/pvldb/vol17/p3428-fogli.pdf
- Grade: A (peer-reviewed, CAS-latency heatmaps across three architectures)
- Bucket: chiplet-topology. Core-to-core latency heatmaps: AMD EPYC Milan spans 24ns within a chiplet to 10x higher across — average 106ns; Intel Sapphire Rapids uniform at 59ns; Graviton uniform at 48ns. Communication-heavy parallel workloads on AMD must be chiplet-aware; latency-insensitive bandwidth-bound inference mostly must not — a workload-dependent placement distinction with measured bounds.
