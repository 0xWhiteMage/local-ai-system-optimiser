# Wave: entry 4617 (2026-12-26)

## 4617. attention kernels maintain constant arithmetic intensity of 0.5-1 operations per byte regardless of batch size unlike matmuls whose intensity increases making attention fundamentally unable to benefit from batching — measurement — https://arxiv.org/abs/2503.08311

- Grade: B+ (controlled measurement, H100)
- Bucket: serving. The attention batching immunity formalized: kv reads scale exactly with compute making attention bandwidth-bound at every batch size — serving capacity ceilings are attention-bandwidth ceilings — attention constant intensity. Batch immune. Fundamental.
