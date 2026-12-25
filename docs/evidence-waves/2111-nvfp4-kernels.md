# Wave: entry 2111 (2026-12-25)

## 2111. nvfp4 is not a trap — missing kernels are: same weights 1.1 tok/s under emulation fallback versus 77.1 with flashinfer cutlass on sm121 — gb10 operator measurement — https://forums.developer.nvidia.com/t/measured-inference-benchmarks-on-a-single-dgx-spark-same-harness-across-ollama-llama-cpp-and-vllm-notes-data-published/379766
- Grade: A- (controlled target-hardware measurement)
- Bucket: gpu-inference. The quantization-format confusion resolved: sm121 lacks the fp4 conversion instruction so compute doesn't accelerate, but the bandwidth saving remains — with correct kernels nvfp4 wins on bandwidth-bound hardware. A 70x spread between emulation and native kernels means checking the kernel-path log line matters more than the format name. Engine version and kernel availability are first-order again.
