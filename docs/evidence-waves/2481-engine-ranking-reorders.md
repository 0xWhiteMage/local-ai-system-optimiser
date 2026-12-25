# Wave: entry 2481 (2026-12-25)

## 2481. engine rankings reorder across production traces: sglang wins multi turn via radix prefix reuse, sarathi wins single turn — goodput varies 2.5x across engines on identical hardware — production trace replay — https://pinnaclepubs.com/index.php/JSISI/article/download/1068/1010/3091
- Grade: A- (controlled production-trace replay)
- Bucket: serving-config. The engine-selection evidence deepened: there is no best engine — the ranking depends on the workload's prefix-reuse structure. Multi-turn workloads reward radix caching; single-turn reward other scheduling. Engine choice is a workload-matching decision, quantified at 2.5x goodput. Replication and extension of the no-universal-engine evidence at production fidelity.
