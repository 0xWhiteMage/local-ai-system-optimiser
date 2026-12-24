# Wave: entry 1631 (2026-12-24)

## 1631. c-state exit latency measured precisely: 33-48 microseconds to wake a core from deep sleep, rising when the second socket idles — skylake-sp measurement — https://arxiv.org/pdf/1905.12468
- Grade: A- (systematic measurement)
- Bucket: cpu-power. The idle-latency tradeoff in numbers: C6 exit costs 33-48us per wake — an eternity at network or decode iteration timescales. Cross-socket wakes cost more. For bursty inference serving, deep sleep saves power exactly when the workload can tolerate the wake latency — corroborating the ledger's sleep-state irreducibility findings with precise numbers.
