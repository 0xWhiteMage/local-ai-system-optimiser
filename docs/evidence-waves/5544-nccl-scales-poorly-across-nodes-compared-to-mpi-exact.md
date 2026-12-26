# Wave: entry 5544 (2026-12-26)

## 5544. nccl all reduce is substantially faster within a node but scales poorly across nodes compared to mpi making cross node tensor parallelism pay a collective penalty beyond raw bandwidth — controlled measurement — https://www.cs.umd.edu/~bhatele/pubs/pdf/2026/cais2026.pdf

- Grade: A- (controlled measurement)
- Bucket: serving-evidence. The nccl inter node weakness: collectives scale poorly across nodes making multi node tensor parallelism doubly penalized — measured replicated.
