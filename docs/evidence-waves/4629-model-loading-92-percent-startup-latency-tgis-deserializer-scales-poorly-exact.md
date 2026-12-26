# Wave: entry 4629 (2026-12-26)

## 4629. model loading accounts for an average of 92 percent of startup latency in production inference serving with deserialization throughput far below storage maximum making loading the dominant startup cost — measurement — https://arxiv.org/pdf/2505.23072

- Grade: B+ (controlled measurement, multiple models)
- Bucket: serving. The loading dominance measured across engines: startup is almost entirely model loading with deserialization cpu-bound not storage-bound making parallel loading the key optimization — 92 percent of startup. cpu-bound not storage. Parallelize.
