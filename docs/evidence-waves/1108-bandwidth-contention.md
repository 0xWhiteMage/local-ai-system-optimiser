# Wave: entry 1108 (2026-12-24)

## 1108. gb10 bandwidth under concurrent inference load: idle 229-230 GB/s copy/triad drops sharply with vllm running — NVIDIA forum measurement — https://forums.developer.nvidia.com/t/the-ddr-bandwidth-is-significantly-lower-than-the-claimed-273gb-s/363238/1
- Grade: B (single-system controlled three-state comparison, methodology documented)
- Bucket: bandwidth-contention. Small-working-set copy/triad benchmarks run concurrently with active vLLM inference on a DGX Spark drop sharply versus idle baseline — measured confirmation that unified-memory bandwidth is a contended resource, so microbenchmark bandwidth claims must state the concurrent-load state.
