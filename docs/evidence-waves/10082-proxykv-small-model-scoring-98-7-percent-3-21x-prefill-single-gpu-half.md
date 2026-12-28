# Wave: entry 10082 (2026-12-26)

## 10082. Cross-model proxy KV-pruning measurement across Llama-3.1, Qwen-2.5, and Qwen-3 families with targets 7B-32B on LongBench/SCBench/RULER: offloading importance scoring to a lightweight same-family small model executed asynchronously to the large target recovers about 98.7 percent of high-precision reconstruction accuracy while delivering up to 3.21x prefilling speedup on dual-GPU — but only about 1.5x on a shared single GPU. The speedup halves when proxy and target share one device: asynchronous-offload gains are partly parallelism-of-hardware gains, and single-GPU consumer deployments cannot realize the headline number. KV-importance information is substantially model-independent within a family — the small model scores what the large model needs — so scoring precision does not require scoring cost. Headline speedups in the inference-optimisation literature should be quoted with their hardware-parallelism assumptions: 3x dual-GPU vs 1.5x single-GPU is the difference between datacenter and consumer economics on identical software. https://arxiv.org/abs/2605.16360

- Grade: A-
- Bucket: memory-hierarchy
