# Wave: entry 3899 (2026-12-26)

## 3899. production kv cache reuse is skewed across requests with single-turn reuse as important as multi-turn: cache eviction design assumptions from synthetic workloads are wrong — measurement — https://www.usenix.org/conference/atc25/presentation/wang-jiahao

- Grade: A (usenix atc production measurement)
- Bucket: serving. The cache-reuse production correction: real workloads reuse prefixes within single turns not just across conversation turns — eviction policies designed for multi-turn patterns mismatch production. Cache sizing and eviction need workload-specific validation. Serving cache design is empirically constrained.
