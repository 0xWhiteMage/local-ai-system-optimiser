# Wave: entry 4297 (2026-12-26)

## 4297. memory bandwidth saturation causes throughput plateau where batch scaling stops helping: decode throughput is bandwidth-limited not compute-limited making batch scaling ineffective — measurement — https://knlp.io/memory_traffic_saturation_in_autoregressive_decode.md

- Grade: B+ (controlled measurement)
- Bucket: serving. The bandwidth saturation confirmed: throughput plateaus when bandwidth saturates making decode scaling bandwidth-limited — bandwidth is the ceiling. Batch cannot help. Memory is saturated.
