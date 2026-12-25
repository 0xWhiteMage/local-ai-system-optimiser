# Wave: entry 2247 (2026-12-25)

## 2247. serving latency explodes nonlinearly when request rate crosses capacity: gradual then sudden — queue length grows infinitely — vllm original measurement — https://arxiv.org/abs/2309.06180
- Grade: A (canonical peer-reviewed measurement)
- Bucket: serving-config. The capacity-cliff shape documented at the source: below capacity latency rises gently, above it latency explodes without bound. Operating near capacity is the dangerous regime — small load increases produce unbounded latency increases. Headroom is not waste; it's the price of bounded latency. Directly relevant to memory-capacity configuration: gpu_memory_utilization headroom is latency insurance.
