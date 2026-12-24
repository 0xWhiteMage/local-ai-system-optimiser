# Wave: entry 1697 (2026-12-24)

## 1697. driver 590+ required for cuda graphs on gb10: driver 580 capture crashes with illegal instruction, enforce-eager workaround costs 2.8x single-stream throughput — dgx spark vllm operator measurement — https://github.com/NathanMaine/NVIDIA-DGX-Spark-with-vLLM/blob/main/README.md
- Grade: B+ (controlled operator measurement on target hardware)
- Bucket: driver-version. On GB10 the driver version decides whether CUDA graphs work at all: 580 crashes capture, 595 delivers 70 vs 25 tok/s single-stream. Resolves the earlier negative-result tension: graphs hurt some PyTorch workloads but are load-bearing for vLLM serving on this hardware. Driver currency is a first-order inference variable on GB10 specifically.
