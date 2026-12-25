# Wave: entry 2665 (2026-12-25)

## 2665. gpu demand paging processes faults in batches introducing large scale serialization: batched fault handling hurts execution throughput — asplos measurement — https://ramyadhadidi.github.io/files/kim-asplos20.pdf
- Grade: A (peer-reviewed measurement)
- Bucket: gpu-memory. The demand paging serialization mechanism: the gpu runtime batches page faults for amortization but the batching itself serializes execution. Managed memory convenience has structural throughput cost independent of data volume. Uvm for inference is a development convenience with production cost — replication of the managed memory performance evidence with mechanism.
