# Wave: entry 1317 (2026-12-24)

## 1317. nps1 beats nps4 for llama inference despite losing sysbench reads: numa partitioning effect is workload-dependent on epyc — measured comparison — https://github.com/AUGMXNT/speed-benchmarking/blob/main/epyc-mbw-testing/results.txt
- Grade: B (controlled paired hardware measurement, community)
- Bucket: numa. NUMA partitioning inversion measured on EPYC: NPS4 wins sysbench memory reads (187 vs 149 GiB/s) but LOSES llama.cpp inference (36.0 vs 38.2 tok/s) — the synthetic-bandwidth-optimal configuration is not the inference-optimal one. Single-process inference spanning nodes behaves differently from parallel bandwidth benchmarks: NUMA BIOS tuning cannot be validated with synthetic bandwidth alone, corroborating the no-universal-NUMA-winner finding.
