# Wave: entry 1792 (2026-12-25)

## 1792. io_uring wins inference datapaths while gds wins training: phase-aware evaluation over 25000 configurations — cpu efficiency per core is the key differentiator among cpu-mediated paths — storage architecture study — https://doi.org/10.1145/3788106
- Grade: A- (massive systematic evaluation)
- Bucket: io-storage. The storage datapath choice is pipeline-phase-dependent: inference small-io favors io_uring, training coarse sequential favors gpu-direct. GB/s per core emerges as the efficiency metric — cpu cost per byte moved is the datapath comparison dimension. Aligning datapath to phase narrows the storage-compute gap measurably.
