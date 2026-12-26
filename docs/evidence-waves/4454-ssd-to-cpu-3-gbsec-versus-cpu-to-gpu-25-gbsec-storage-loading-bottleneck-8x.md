# Wave: entry 4454 (2026-12-26)

## 4454. ssd to cpu memory transfer peaks at 3.0 gbsec while cpu to gpu reaches 25 gbsec making storage the model loading bottleneck by 8x — measurement — https://link.springer.com/article/10.1007/s11227-025-07646-4

- Grade: B+ (controlled measurement)
- Bucket: serving. The loading bottleneck documented: storage bandwidth is 8x slower than gpu transfer making model loading storage-bound not gpu-bound — storage bottlenecks loading. Gpu waits. Storage is the wall.
