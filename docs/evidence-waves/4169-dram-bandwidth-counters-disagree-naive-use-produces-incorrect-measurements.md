# Wave: entry 4169 (2026-12-26)

## 4169. different hardware counters seemingly measuring the same bandwidth produce different results with only memory-controller-internal counters correct: dram measurement requires hardware-specific validation not naive counter reading — measurement — https://dl.acm.org/doi/10.1145/3368474.3368476

- Grade: A (peer-reviewed measurement)
- Bucket: linux-memory. The counter disagreement documented: bandwidth measurement is unreliable without understanding which counters are correct making naive performance monitoring systematically misleading — memory measurement requires counter validation. Counters lie differently. Only memory-controller counters are right.
