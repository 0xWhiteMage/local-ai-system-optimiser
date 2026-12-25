# Wave: entry 2230 (2026-12-25)

## 2230. kernel fusion directly speedups small-model inference because fp16 kernel time approaches launch overhead: 0.01ms per kernel on a 4090 — awq implementation evidence — https://proceedings.mlsys.org/paper_files/paper/2024/file/42a452cbafa9dd64e9ba4aa95cc1ef21-Paper-Conference.pdf
- Grade: A- (implementation measurement)
- Bucket: gpu-inference. The launch-overhead floor quantified: individual kernel execution times are comparable to launch overhead itself — fusion isn't a marginal optimization, it's structural. Explains cuda graphs' benefit shape and why unoptimized engines leave large factors on the table for small workloads. Engine quality matters most exactly where kernels are small — which is decode.
