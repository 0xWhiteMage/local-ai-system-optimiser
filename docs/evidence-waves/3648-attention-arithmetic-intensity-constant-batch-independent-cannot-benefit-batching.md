# Wave: entry 3648 (2026-12-26)

## 3648. attention kernel arithmetic intensity stays constant at 0.5-1 operations per byte across all batch sizes unlike matmul: attention cannot benefit from batching because performance is fundamentally dram-read-constrained — measurement — https://arxiv.org/pdf/2503.08311v2.pdf

- Grade: B+ (controlled measurement)
- Bucket: inference-physics. The attention-batching immunity mechanized: kv reads scale exactly with batch so arithmetic intensity never rises — attention saturates dram bandwidth at maximum batch representing the hardware ceiling. Serving capacity is attention-bandwidth-bound at scale. Explains why compute optimization cannot help large-batch serving.
