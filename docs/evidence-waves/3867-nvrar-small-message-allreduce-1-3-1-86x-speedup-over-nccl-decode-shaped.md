# Wave: entry 3867 (2026-12-26)

## 3867. replacing nccl all-reduce with reduction-tree-aware routing accelerates decode-phase tensor parallelism 1.3-1.86x because decode messages are small enough that latency dominates — measurement — https://dl.acm.org/doi/pdf/10.1145/3786335.3813165

- Grade: A- (peer-reviewed measurement)
- Bucket: serving. The decode-communication optimization validated: gains concentrate in the small-message regime exactly where decode operates and evaporate as concurrency pushes message sizes up — communication optimization is message-size-regime-dependent. Stock collective libraries leave 30-86 percent on the table for decode-shaped traffic. Engine-level communication choice matters more than fabric.
