# Wave: entry 1881 (2026-12-25)

## 1881. continuous batching quantified on production traces: throughput 4.2 to 11.0 requests/s and p99 ttft 2150 to 890ms versus static; chunked prefill trades 40.6 percent tpot improvement for 16.7 percent ttft cost — empirical comparison — https://spectrumofresearch.com/index.php/sr/article/view/58
- Grade: A- (controlled comparison, production traces)
- Bucket: serving-reliability. The scheduling multiplier measured independent of any os tuning: batching policy alone is worth 2.6x throughput and 2.4x tail latency — larger than most kernel knobs combined. Chunk size is an explicit ttft-tpot trading dial. These are engine-owned decisions, but the magnitude makes the point again: engine configuration dominates os tuning for serving, and the os tuner's job is to not be the bottleneck.
