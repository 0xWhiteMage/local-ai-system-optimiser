# Wave: entry 2129 (2026-12-25)

## 2129. meta production: disaggregated serving worth 30 percent capacity savings for online strict-slo traffic while continuous batching wins offline throughput — fleet deployment evidence — https://proceedings.mlsys.org/paper_files/paper/2026/file/97dc07f1253ab33ee514f395a82fa7cc-Paper-Conference.pdf
- Grade: A (production fleet deployment)
- Bucket: serving-config. The disaggregation question resolved at production scale — the answer is traffic-shape-determined: strict-latency online traffic benefits, throughput-oriented offline doesn't. Meta runs both. Reconciles with the equal-resource negative replication: disaggregation wins under slo constraints, loses on raw throughput. The deployment question is what are your slos, not which architecture is better.
