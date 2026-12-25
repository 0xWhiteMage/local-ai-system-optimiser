# Wave: entry 2078 (2026-12-25)

## 2078. io datapath optimum is pipeline-phase-dependent: io_uring lowest latency for inference random io, gpudirect storage best for sequential model loading — 25000-configuration evaluation — https://dl.acm.org/doi/10.1145/3788106
- Grade: A (massive systematic evaluation, peer-reviewed)
- Bucket: storage-io. The storage evidence generalized: no single io path is best — inference serving and model loading have opposite io shapes needing different mechanisms. Cpu efficiency measured in gb/s per core emerges as the key differentiator. For inference hosts: loading path (sequential, gds-style) and serving path (small random, io_uring) are separate optimization surfaces. Supports the phase-aware storage advisory framing.
