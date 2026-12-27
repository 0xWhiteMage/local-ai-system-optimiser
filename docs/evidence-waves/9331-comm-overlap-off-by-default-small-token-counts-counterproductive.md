# Wave: entry 9331 (2026-12-26)

## 9331. Tensor-parallel communication overlap is off by default in vLLM, SGLang and TensorRT-LLM despite 20% communication overhead even over NVLink: token counts per iteration are kept small for low-latency serving, and decomposing smaller workloads for overlap makes performance worse — overlap benefit is workload-size dependent, not universal. https://arxiv.org/abs/2505.11329

- Grade: A
- Bucket: parallelism
