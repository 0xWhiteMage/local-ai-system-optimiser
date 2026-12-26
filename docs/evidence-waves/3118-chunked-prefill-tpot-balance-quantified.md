# Wave: entry 3118 (2026-12-26)

## 3118. 512-token chunked prefill lowers p99 tpot 40.6 percent for a 16.7 percent median ttft increase: the chunk size is a tunable latency balance point, not a free win — production-trace measurement — https://spectrumofresearch.com/index.php/sr/article/view/58

- Grade: B+ (controlled measurement)
- Bucket: serving. The chunked-prefill tradeoff operationalised: decode latency protection is bought with time-to-first-token cost, and the exchange rate depends on chunk size. Replicates the redistribute-not-reduce finding with production traces: chunked prefill is a latency-shaping tool, not an optimization. Configuration depends on which latency the deployment cares about.
