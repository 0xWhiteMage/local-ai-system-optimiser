# Wave: entry 2132 (2026-12-25)

## 2132. rocm hip achieves 40 percent of memory bandwidth on gfx1151 where vulkan reaches 58 percent: backend bandwidth fraction determines moe throughput — reproduced at 88-94 percent — cross-backend measurement — https://github.com/ggml-org/llama.cpp/issues/24438
- Grade: A- (reproduced cross-backend measurement)
- Bucket: amd-platform. The backend-selection evidence on target amd hardware quantified in bandwidth terms: same hardware, same model — the backend determines what fraction of memory bandwidth the workload achieves. Hip's deficiency replicates but smaller in independent reproduction — version-sensitive. Backend choice on strix halo is a 1.5x throughput variable, engine-owned but real.
