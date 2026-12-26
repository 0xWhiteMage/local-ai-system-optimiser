# Wave: entry 3059 (2026-12-26)

## 3059. nccl allreduce is 1.5-2x slower than mpi for decode-sized messages across nodes: latency-optimal recursive doubling beats bandwidth-optimized collectives at small sizes — measurement — https://dl.acm.org/doi/pdf/10.1145/3786335.3813165

- Grade: A- (peer-reviewed measurement)
- Bucket: tensor-parallel. The library-size mismatch replicated across interconnects: nccl optimizes for the large-message training regime and its small-message latency scaling is worse than mpi implementations designed for latency. The collective library is part of the decode performance story on multi-node inference. Validates small-collective overhead findings across independent infrastructures.
