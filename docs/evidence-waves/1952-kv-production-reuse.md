# Wave: entry 1952 (2026-12-25)

## 1952. kv reuse patterns in production differ from every synthetic assumption: single-turn request reuse matters as much as multi-turn — large-cloud-provider measurement — atc study — https://www.usenix.org/conference/atc25/presentation/wang-jiahao
- Grade: A (production fleet measurement)
- Bucket: kv-cache. Production kv reuse is nothing like the benchmarks: synthetic workloads miss the dominant reuse patterns entirely. Single-turn traffic reuses as much as multi-turn in production — cache evaluation on synthetic multi-turn conversations measures the wrong workload. Validates the production-vs-benchmark gap evidence line for yet another subsystem.
