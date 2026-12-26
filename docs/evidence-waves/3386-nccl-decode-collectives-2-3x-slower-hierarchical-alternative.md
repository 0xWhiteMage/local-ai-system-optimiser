# Wave: entry 3386 (2026-12-26)

## 3386. hierarchical allreduce achieves 1.9-3.6x lower latency than nccl for the 128kb-2mb message sizes that dominate tensor-parallel decode: the default collective library leaves most of the fabric idle — measurement — https://dl.acm.org/doi/pdf/10.1145/3786335.3813165

- Grade: A- (peer-reviewed measurement)
- Bucket: tensor-parallelism. The collective-library gap quantified on production interconnects: nccl is tuned for large training messages not small decode ones. Another replication that tp decode performance is communication-library-bound — engine-level mitigation exists but is not default.
