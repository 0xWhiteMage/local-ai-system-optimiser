# Wave: entry 4469 (2026-12-26)

## 4469. meta migrated online services to disaggregated runtime for around 30 percent capacity savings while keeping continuous batching for offline throughput-oriented workloads — production documentation — https://proceedings.mlsys.org/paper_files/paper/2026/file/97dc07f1253ab33ee514f395a82fa7cc-Paper-Conference.pdf

- Grade: A (production documentation, Meta)
- Bucket: serving. The runtime split validated: online latency-critical work uses disaggregation while offline batch uses continuous batching making architecture workload-dependent at the largest scale — architecture splits by workload. Online disaggregates. Offline batches.
