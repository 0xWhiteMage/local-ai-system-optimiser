# Wave: entry 3401 (2026-12-26)

## 3401. meta migrated online services to disaggregated runtime for around 30 percent capacity savings while keeping continuous batching for offline throughput workloads — production measurement — https://proceedings.mlsys.org/paper_files/paper/2026/file/97dc07f1253ab33ee514f395a82fa7cc-Paper-Conference.pdf

- Grade: A (peer-reviewed production measurement)
- Bucket: serving. The runtime-split validated at the largest scale: disaggregation wins where latency slos bind and loses where throughput is the only goal — the two workload classes want opposite architectures. Disagg measured 1.5-1.8x throughput under strict slo for 70b. No single serving architecture is optimal across workload classes.
