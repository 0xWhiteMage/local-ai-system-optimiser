# Wave: entry 2807 (2026-12-26)

## 2807. measuring gpu memory traffic on gb10 without c2c telemetry: counters observe l2 not wire bytes — reading them as c2c payload relies on memory-controller placement assumptions — measurement methodology — https://arxiv.org/abs/2611.29915

- Grade: B+ (measurement methodology)
- Bucket: gb10-memory. The telemetry gap documented: the gb10 exposes no direct c2c wire counters, so every fabric-bandwidth measurement is an inference from l2 observations with stated assumptions. Cross-paper bandwidth disagreements partly reflect measurement-layer confusion — what the counter observes is not what the wire carries. Instrumentation-first validated again at the fabric level.
