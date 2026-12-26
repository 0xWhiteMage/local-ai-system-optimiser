# Wave: entry 4810 (2026-12-26)

## 4810. eliminating non-scalable per-request overheads in distributed inference yields 1.7-1.9x throughput improvement beyond amdahl limits because fixed overheads dominate at scale — measurement — https://arxiv.org/abs/2606.01927

- Grade: B+ (controlled measurement, 8-GPU testbeds)
- Bucket: serving. The overhead-dominated scaling: scaling limits come from removable per-request overheads not fundamental serialization making most amdahl pessimism engineering debt — 1.7-1.9x removable. overhead-dominated. engine-owned.
