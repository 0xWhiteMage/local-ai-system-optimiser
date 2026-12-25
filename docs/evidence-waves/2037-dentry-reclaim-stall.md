# Wave: entry 2037 (2026-12-25)

## 2037. metadata cache deallocation latency exceeds one second at ten million files: direct reclaim stalls scale with accessed-file count — measured analysis — https://doi.org/10.1109/tmag.2013.2252605
- Grade: A- (controlled measurement)
- Bucket: memory-reclaim. The reclaim-stall scaling law: deallocation latency grows with metadata cache population, not memory size — file-server-class workloads hit second-scale stalls. Inference relevance is indirect (model hosts are not file servers) but dataset-heavy machines with millions of small files approach the regime. Reclaim latency is workload-history-dependent, not just memory-pressure-dependent.
