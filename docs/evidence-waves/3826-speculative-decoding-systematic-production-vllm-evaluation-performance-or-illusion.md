# Wave: entry 3826 (2026-12-26)

## 3826. first systematic speculative decoding study on production vllm across variants, workloads, batch sizes and model scales: verification by the target model remains the dominant cost while acceptance varies dramatically — measurement — https://proceedings.mlsys.org/paper_files/paper/2026/file/554e056fe2b6d9fd27ffcd3367ae1267-Paper-Conference.pdf

- Grade: A (mlsys systematic study)
- Bucket: serving. The speculation evidence consolidated at production scale: median tpot can look favorable while p99 reverses because decode latency is bimodal — batch acceptance produces near-zero intervals while failures cost both draft and verification. Evaluation with standard metrics is misleading for this mechanism. Speculation benefits are workload-and-metric-dependent — advisory-tier evidence confirmed.
