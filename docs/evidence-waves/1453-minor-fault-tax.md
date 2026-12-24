# Wave: entry 1453 (2026-12-24)

## 1453. lazy-allocation minor faults cost up to 29 percent of execution time: each fault thousands of cycles — kernel overhead measurement — https://dl.acm.org/doi/10.1145/3547142
- Grade: A (peer-reviewed)
- Bucket: page-faults. The minor-fault tax quantified: lazy allocation means every first-touch triggers a fault costing thousands of cycles — up to 29% of execution time for memory-intensive workloads. First-touch costs are not amortized-away at large footprints; they're proportional to footprint. Memory-resident inference pays this at model load, per allocation pattern.
