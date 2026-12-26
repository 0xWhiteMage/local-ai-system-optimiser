# Wave: entry 2711 (2026-12-26)

## 2711. kubernetes 1.37 memory qos beta enabled by default: memoryThrottlingFactor null writes no memory.high, tiered protection through memory.min and memory.low — file-backed page cache counts in protected charges — vendor documentation analysis — https://gpusmith.com/articles/en/kubernetes-1-37-memory-qos-gpu-inference

- Grade: B+ (vendor documentation analysis)
- Bucket: containers. The platform default matters now: kubernetes memory QoS is beta and on-by-default, meaning memory.high throttling becomes a fleet-wide default behavior operators may not know they have. Protection charges include file-backed page cache — a model-loading neighbor pod counts against your protection even doing no GPU work. Host memory and GPU memory require separate budgets — the device-headroom-is-not-host-headroom distinction.
