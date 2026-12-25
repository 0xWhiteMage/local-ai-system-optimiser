# Wave: entry 2622 (2026-12-25)

## 2622. flashattention io awareness principle: exact attention speedup comes from reducing hbm accesses not computation — tiling plus recomputation, memory grows linearly — neurips — https://papers.neurips.cc/paper_files/paper/2022/file/67d57c32e20fd0a7a302cb81d36e40d5-Paper-Conference.pdf
- Grade: A (peer-reviewed)
- Bucket: inference-architecture. The foundational io aware kernel result: attention performance is memory traffic not arithmetic — the same mathematics reorganized around memory hierarchy yields multiples. Validates the memory bandwidth centric model of inference performance at the kernel level. Engine kernels embody this — the software stack's maturity determines how much of theoretical bandwidth inference actually uses.
