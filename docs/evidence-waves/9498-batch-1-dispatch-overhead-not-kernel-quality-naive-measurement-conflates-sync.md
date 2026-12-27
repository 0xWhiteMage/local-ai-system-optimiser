# Wave: entry 9498 (2026-12-26)

## 9498. WebGPU batch-1 inference measurement: naive single-operation measurements overestimate per-dispatch cost by conflating dispatch with synchronization; controlled fusion experiments show dispatch overhead rather than kernel quality is the bottleneck at batch size 1, with dispatch count the isolated cause — kernel microbenchmark improvements cannot help browser and edge single-stream inference where per-operation dispatch dominates, so optimization effort should target dispatch amortization not kernel quality. https://arxiv.org/abs/2608.08730

- Grade: A-
- Bucket: measurement-validity
