# Wave: entry 4146 (2026-12-26)

## 4146. lora residency cliff inflates ttft p99 orders of magnitude while throughput stays constant when active adapters exceed resident slots: capacity violation is latency-shaped not throughput-shaped — measurement — https://proceedings.mlr.press/v306/zhang26dg.html

- Grade: A (peer-reviewed measurement)
- Bucket: serving. The adapter residency cliff documented: exceeding lora capacity causes latency explosion invisible in throughput making adapter capacity violations detectable only in tail latency — multi-model serving cliffs are latency-shaped. Throughput hides the cliff. Adapter capacity is binary.
