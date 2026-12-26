# Wave: entry 3669 (2026-12-26)

## 3669. kv cache read bandwidth is 186 times write bandwidth during inference because entries are written once but read repeatedly: offload optimization must prioritize read path not symmetric transfer — measurement — https://atlarge-research.com/pdfs/2025-cheops-llm.pdf

- Grade: B+ (controlled measurement)
- Bucket: kv-cache. The read-write asymmetry quantified: the traffic pattern is maximally skewed so offload design optimizing write throughput wastes effort — cache effectiveness is read-path-determined. Transfer-time models assuming symmetric bandwidth mispredict offload benefit by orders of magnitude.
