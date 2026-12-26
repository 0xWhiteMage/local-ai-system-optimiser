# Wave: entry 3640 (2026-12-26)

## 3640. nccl all-reduce is substantially faster within a node but 1.5-2x slower than mpi across nodes for 512kb-1mb decode-relevant messages with latency growing faster with size — measurement — https://dl.acm.org/doi/pdf/10.1145/3786335.3813165

- Grade: A- (peer-reviewed measurement)
- Bucket: distributed. The nccl cross-node weakness quantified: the dominant collective library is optimized for intra-node nvlink and loses to mpi across nodes — library selection matters as much as interconnect. Multi-node tensor parallelism inherits this penalty at exactly decode message sizes. Engine defaults are not optimal for multi-node.
