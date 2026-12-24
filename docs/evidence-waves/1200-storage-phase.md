# Wave: entry 1200 (2026-12-24)

## 1200. inference storage datapath: io_uring lowest latency for inference small random io; gds excels only for training-scale sequential — 25000-configuration study — https://doi.org/10.1145/3788106
- Grade: A (peer-reviewed, automated evaluation across 25,000+ configurations and production traces)
- Bucket: storage. Phase-aware datapath evaluation: io_uring wins inference (small random I/O, lowest latency) while GPUDirect Storage wins pre-training/fine-tuning (coarse sequential); CPU efficiency in GB/s per core is the key differentiator among CPU-mediated paths. The storage datapath should be aligned with the pipeline phase — no single choice serves both.
