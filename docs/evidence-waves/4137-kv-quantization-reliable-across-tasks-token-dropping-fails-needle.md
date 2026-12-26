# Wave: entry 4137 (2026-12-26)

## 4137. kv cache quantization performs reliably across all task categories while token dropping fails needle retrieval because eviction can discard critical tokens: compression method determines failure mode — measurement — https://aclanthology.org/2024.findings-emnlp.266.pdf

- Grade: A (peer-reviewed benchmark)
- Bucket: serving. The compression method asymmetry documented: quantization degrades uniformly but never catastrophically while eviction can be catastrophic on specific tasks making compression choice a risk-profile decision — kv compression safety is method-dependent. Quantization degrades gracefully. Eviction fails catastrophically.
