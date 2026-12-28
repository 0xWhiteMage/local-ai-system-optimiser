# Wave: entry 10013 (2026-12-26)

## 10013. Cross-architecture compiler evaluation across the Berkeley Dwarfs running identical pragma-annotated code on Tenstorrent Blackhole, Zen5 CPU, and A100 GPU: fit to the architecture determines where the accelerator is beneficial — for the most matrix-engine-native workload, unmodified code matches cuBLAS on the A100, while workloads dominated by elementwise operations or strided data movement are BETTER served by the CPU or GPU. Accelerator advantage is workload-shape-dependent at the level of memory-access structure, not kernel category: spatial dataflow wins exactly where the computation is dense matrix algebra and loses where it is data movement. Porting effort is no longer the binding constraint — one or two pragma lines reach within a small factor of hand-written kernels — so the remaining determinant is architectural fit, which must be measured per workload rather than assumed from accelerator marketing. The deployment question is which fractions of a workload are matrix-native, and mixed workloads belong on mixed hardware. https://arxiv.org/abs/2612.39925

- Grade: A-
- Bucket: memory-hierarchy
