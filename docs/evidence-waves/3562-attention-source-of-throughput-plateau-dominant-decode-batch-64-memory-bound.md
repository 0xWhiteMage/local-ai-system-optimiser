# Wave: entry 3562 (2026-12-26)

## 3562. attention becomes the dominant decode component at batch sizes above 64 and is the primary source of the throughput plateau while remaining memory-bound across all configurations: scaling limits live in attention — measurement — https://arxiv.org/abs/2607.29575

- Grade: A- (peer-reviewed measurement)
- Bucket: inference-physics. The plateau mechanism identified at kernel level: attention arithmetic intensity grows only marginally with batch because kv reads scale with batch exactly like compute — batch cannot lift attention out of the memory-bound regime. Serving capacity ceilings are attention-bandwidth ceilings at scale not weight-bandwidth ceilings.
