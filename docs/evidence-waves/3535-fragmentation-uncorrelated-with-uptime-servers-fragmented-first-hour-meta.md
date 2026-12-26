# Wave: entry 3535 (2026-12-26)

## 3535. memory fragmentation has no correlation with server uptime pearson 0.003: servers become highly fragmented within the first hour of running workloads and stay that way — measurement — http://www.cs.cmu.edu/~dskarlat/publications/contiguitas_isca23.pdf

- Grade: A (Meta fleet measurement)
- Bucket: linux-memory. The fragmentation-age myth retired with fleet data: 23 percent of production servers cannot allocate even one 2mb contiguous block and rebooting does not help because fragmentation re-establishes immediately — it is a steady-state property of workload allocation patterns not wear. Fresh-boot benchmarks measure a state production never sees. Validates state-dependent benchmarking.
