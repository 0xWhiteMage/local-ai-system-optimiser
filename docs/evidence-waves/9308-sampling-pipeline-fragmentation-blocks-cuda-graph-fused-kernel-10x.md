# Wave: entry 9308 (2026-12-26)

## 9308. Sampling is a hidden inference cost: existing implementations accelerate only subsets of the logit-processing pipeline, rely on multiple kernel launches, or assume homogeneous sampling across a batch — blocking CUDA Graph execution in dynamic serving; vertically fusing the full sampling pipeline into one CUDA-Graph-compatible kernel gives up to 10x top-k speedup. https://arxiv.org/abs/2607.20475

- Grade: A-
- Bucket: measurement
