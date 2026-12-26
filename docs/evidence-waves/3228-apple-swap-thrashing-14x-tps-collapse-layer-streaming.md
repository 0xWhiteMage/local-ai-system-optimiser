# Wave: entry 3228 (2026-12-26)

## 3228. over-aggressive memory residency on apple silicon triggers swap thrashing that drops generation speed 14x: even fully resident streaming is 36 percent slower than baseline — measurement — https://atomgradient.github.io/MLXLayerStream/paper.pdf

- Grade: B+ (controlled measurement)
- Bucket: apple-silicon. The unified-memory swap cliff replicated on-device: crossing the residency threshold does not degrade gracefully — ios swap thrashing collapses throughput by an order of magnitude while flat memory metrics look stable. Validates the macgpu headroom design with a mechanism-level replication: memory headroom is not efficiency waste, it is the difference between serving and collapse.
