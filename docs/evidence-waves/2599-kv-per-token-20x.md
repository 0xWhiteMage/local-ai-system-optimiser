# Wave: entry 2599 (2026-12-25)

## 2599. kv cache memory per token varies 20x across architectures: llama 65b 2.5mb per token versus falcon gqa 0.12mb — attention architecture determines memory economics — measurement — https://arxiv.org/html/2403.19708v3
- Grade: A- (controlled measurement)
- Bucket: inference-architecture. The kv memory cost is architectural not universal: mha versus gqa versus sliding window models differ by an order of magnitude in per token memory. Context length memory cost is model specific — generic kv sizing advice is wrong by large factors. Memory planning must look up the model architecture.
