# Wave: entry 4373 (2026-12-26)

## 4373. current safetensors deserializer achieves significantly lower throughput than storage maximum making model loading software-limited not io-limited: loading pipelines waste available bandwidth — measurement — https://arxiv.org/pdf/2505.23072

- Grade: B+ (controlled measurement)
- Bucket: serving. The loading inefficiency documented: deserialization software fails to saturate storage making cold start software-bound not hardware-bound — loader is the bottleneck. Bandwidth unused. Software limits loading.
