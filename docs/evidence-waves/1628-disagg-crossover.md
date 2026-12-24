# Wave: entry 1628 (2026-12-24)

## 1628. disaggregated serving pays off conditionally: phase disaggregation improves ttft 4.28x median at high load but kv transfer overhead degrades tpot — the crossover is workload-shape dependent — windserve measurement — https://dl.acm.org/doi/full/10.1145/3695053.3730999
- Grade: A (peer-reviewed ISCA)
- Bucket: serving-architecture. Prefill-decode disaggregation trades TTFT for TPOT at the margin: median TTFT improves 4.28x while decode efficiency slightly decreases — and the balance depends on input-length distribution. ShareGPT's wide prompt-length variance is what makes dynamic dispatch win. Whether to disaggregate is a workload-shape question — measured crossover, not architecture religion.
