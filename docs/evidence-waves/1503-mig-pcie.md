# Wave: entry 1503 (2026-12-24)

## 1503. mig partitioning achieves only 1.92x of the theoretical 7x for pcie-bound workloads: pcie bandwidth stays shared and memory bookkeeping adds overhead — mig characterization — https://arxiv.org/pdf/2508.18556
- Grade: A- (controlled systematic evaluation)
- Bucket: gpu-sharing. MIG's isolation is real but incomplete: PCIe bandwidth remains shared across instances, so PCIe-bound colocated workloads reach 1.92x where partitioning promised 7x, and per-slice memory bookkeeping measurably increases de/allocation time. Isolation granularity doesn't extend to the host-link: partitioning compute doesn't partition the IO path.
