# Wave: entry 3095 (2026-12-26)

## 3095. exceeding physical cores in colocated cpu inference jumps scheduling overhead 126.7x and p99 latency 6.4x in a single step: the core-count cliff is abrupt and isa-independent — measurement — https://doi.org/10.5753/eradse.2026.32781

- Grade: B+ (controlled measurement)
- Bucket: cpu-inference. The oversubscription cliff quantified: degradation is not gradual — one thread beyond capacity costs an order of magnitude. Capacity planning for cpu inference must respect the cliff edge exactly, not approximately. Replicates the nonlinearity pattern: system degradation happens at thresholds, not linearly with load.
