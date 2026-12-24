# Wave: entry 1371 (2026-12-24)

## 1371. hardware scaling is asymmetric: blackwell tensor cores double throughput while exponentials and shared memory stall — attention bottlenecks shift per generation — fa4 analysis — https://proceedings.mlsys.org/paper_files/paper/2026/file/ae8b0b5838ba510daff1198474e7b984-Paper-Conference.pdf
- Grade: A (peer-reviewed)
- Bucket: hardware-scaling. Why each GPU generation needs new kernels: Blackwell scales tensor-core throughput 2x while exponential units and shared-memory bandwidth stay flat — the bottleneck migrates from matmul to softmax, so FA4 replaces hardware exponentiation with software emulation. Hardware generations are not uniformly faster versions of each other: performance portability requires re-balancing every generation.
