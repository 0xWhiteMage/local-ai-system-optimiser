# Wave: entry 1263 (2026-12-24)

## 1263. vllm startup latency breakdown: 20.32 seconds total for a 3b model with transformation passes dominating over graph capture — cold start analysis — https://proceedings.mlsys.org/paper_files/paper/2026/file/29416b66c2149872b9d1415a3fd2c5e0-Paper-Conference.pdf
- Grade: A (peer-reviewed, per-phase instrumentation)
- Bucket: cold-start. vLLM initialization dissected: 20.32s total startup for a 3B model with Dynamo transformation passes dominating the time and CUDA graph capturing shortest — the compile/transformation pipeline, not weights loading or graphs, dominates startup. Engine startup optimization targets the wrong phase if it focuses on model loading.
