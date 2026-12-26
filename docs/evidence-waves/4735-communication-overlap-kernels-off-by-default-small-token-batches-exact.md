# Wave: entry 4735 (2026-12-26)

## 4735. compute-communication overlap techniques remain off by default in vllm sglang and tensorrt-llm because small per-iteration token counts make decomposition counterproductive leaving 20 percent nvlink overhead unmitigated — measurement — https://proceedings.mlsys.org/paper_files/paper/2026/file/73ba81c7b25134a559c8a9c39ec1a4c3-Paper-Conference.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: serving. The overlap availability gap: known communication-overlap techniques are disabled by default at serving-relevant batch sizes making tp overhead a standing tax users cannot configure away — off by default. 20% unmitigated. engine-owned.
