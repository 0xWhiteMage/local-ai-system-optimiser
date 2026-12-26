# Wave: entry 2835 (2026-12-26)

## 2835. ksm dynamic memory sharing reduces memory 50 percent for io-bound workloads with little overhead but cpu-bound workloads see insignificant benefit with higher runtime cost — consolidation measurement — https://doi.org/10.1109/ispa.2011.31

- Grade: B+ (peer-reviewed measurement)
- Bucket: linux-memory. The sharing benefit decomposition: static sharing works broadly but dynamic sharing only pays for io-bound workloads — the scan cost is fixed while the benefit depends on what the workload duplicates. Inference workloads are neither typical consolidation targets nor sharing-rich: model memory is unique per instance. Ksm is the wrong tool for inference hosts specifically.
