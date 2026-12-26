# Wave: entry 3911 (2026-12-26)

## 3911. two rdma-connected dgx sparks under tensor parallelism increase peak throughput only 1.36-1.68x versus one — sublinear scaling across 17 checkpoints: interconnect tax eats parallelism gains — measurement — https://arxiv.org/abs/2611.20289

- Grade: A- (controlled measurement)
- Bucket: serving. The gb10 scale-out economics quantified on target hardware: doubling nodes yields far less than double throughput because tp synchronization crosses the 200gbe fabric — scale-out is a capacity expansion not a throughput multiplier. Multi-node inference on spark pays interconnect tax. Parallelism gains are workload-and-topology-shaped.
