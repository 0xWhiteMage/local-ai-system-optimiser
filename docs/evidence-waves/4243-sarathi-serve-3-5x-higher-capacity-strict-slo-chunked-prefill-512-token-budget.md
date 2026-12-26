# Wave: entry 4243 (2026-12-26)

## 4243. sarathi-serve achieves 3.5x higher capacity than vllm under strict slo using 512 token chunk budget: chunked prefill scheduling is a 3.5x capacity multiplier for latency-sensitive serving — measurement — https://doi.org/10.1145/3759441.3759444

- Grade: A (peer-reviewed measurement, OSDI)
- Bucket: serving. The chunked prefill capacity quantified: proper prefill chunking multiplies serving capacity 3.5x making scheduling policy a first-order capacity decision — scheduling is capacity. Chunk size matters. Latency throughput tradeoff is tunable.
