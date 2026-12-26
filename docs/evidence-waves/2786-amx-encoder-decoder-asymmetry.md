# Wave: entry 2786 (2026-12-26)

## 2786. intel amx latency lift is 7-10x for encoder-only models but far more modest for decoder-only: matrix computation 9x faster yet gains concentrate in batched throughput — vendor measurement — https://lenovopress.lenovo.com/lp2167-ai-inferencing-on-intel-cpu-powered-servers-accelerating-llm-performance

- Grade: B (vendor measurement)
- Bucket: cpu-inference. The amx benefit is architecture-asymmetric: encoder workloads parallelize across the batch dimension where matrix units help; autoregressive decode is bandwidth-bound serial work where they mostly cannot. Cpu inference acceleration features help prefill-shaped work — decode stays memory-bound regardless of isa.
