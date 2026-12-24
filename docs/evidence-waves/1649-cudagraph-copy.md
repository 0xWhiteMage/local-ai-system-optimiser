# Wave: entry 1649 (2026-12-24)

## 1649. cuda graphs hurt 25 percent of pytorch workloads: parameter copying into static placeholders consumes up to 24 percent of end-to-end execution time — pygraph analysis — https://arxiv.org/html/2503.19779v2
- Grade: A (systematic study over 116 graphs)
- Bucket: gpu-mechanics. The CUDA-graphs negative result explained mechanistically: parameters are captured by value, so every replay copies mutable arguments into placeholders on the critical path — up to 24% of execution time, scaling with kernel count and argument list size. 29 of 116 graphs across 63 applications measured slower. Graph deployment is workload-shape-dependent even within one framework — corroborating the project's CUDA-graphs advisory with the mechanism.
