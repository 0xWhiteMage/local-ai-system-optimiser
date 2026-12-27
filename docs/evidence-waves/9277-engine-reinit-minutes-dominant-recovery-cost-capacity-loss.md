# Wave: entry 9277 (2026-12-26)

## 9277. Serving recovery: reinitializing an inference engine takes minutes even when weights and compilation artifacts are cached — production deployments overprovision capacity to mask this window; the dominant recovery cost is loss of ready serving capacity not request progress; most failures are device-preserving (process fails while GPU state survives) so snapshot restore beats reinitialization. https://arxiv.org/abs/2609.25451

- Grade: A-
- Bucket: measurement-validity
