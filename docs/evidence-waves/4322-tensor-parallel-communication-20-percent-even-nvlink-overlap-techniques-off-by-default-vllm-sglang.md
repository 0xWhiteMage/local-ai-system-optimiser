# Wave: entry 4322 (2026-12-26)

## 4322. tensor parallelism introduces 20 percent communication overhead even over nvlink and no overlap mitigation is enabled by default in vllm sglang or tensorrt-llm: production tp pays the full communication tax — measurement — https://proceedings.mlsys.org/paper_files/paper/2026/file/73ba81c7b25134a559c8a9c39ec1a4c3-Paper-Conference.pdf

- Grade: A- (peer-reviewed measurement, MLSys)
- Bucket: serving. The tp tax documented: communication costs a fifth of performance even on the fastest interconnect and mitigation is off by default — overlap unused. Communication dominates. Default configs pay full tax.
