# Wave: entry 9836 (2026-12-26)

## 9836. SiblingAttention kernel analysis: hybrid batching and chunked prefill nominally process prefill and decode together, but contention between prefill and decode attention for tensor units causes serialization while leaving vector units underutilized — the parallelism the scheduling technique exists to create is lost at the compute-unit level inside each streaming multiprocessor. Utilization metrics at the GPU level mask the intra-SM resource partition: a batch can be perfectly mixed and still serialize on the contended unit while the complementary unit idles. Joint prefill-decode execution requires unit-level specialization, not just batch-level mixing — scheduling improvements measured end-to-end can be entirely absorbed by an unmeasured hardware-resource bottleneck. Throughput accounting must decompose by functional unit, not just by kernel. https://arxiv.org/abs/2612.05716

- Grade: A-
- Bucket: measurement-validity
