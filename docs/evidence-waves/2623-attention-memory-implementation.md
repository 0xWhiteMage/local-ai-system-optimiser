# Wave: entry 2623 (2026-12-25)

## 2623. attention algorithms memory footprint determines feasible context: non io aware attention ooms before 64k while flashattention scales linearly — neurips measurement — https://papers.neurips.cc/paper_files/paper/2022/file/67d57c32e20fd0a7a302cb81d36e40d5-Paper-Conference.pdf
- Grade: A (peer-reviewed measurement)
- Bucket: inference-architecture. Context length feasibility is implementation dependent: the same model with different attention kernels has different memory ceilings. Memory planning for long context must account for which attention implementation the engine selects — often configurable, often defaulted suboptimally for memory constrained hardware.
