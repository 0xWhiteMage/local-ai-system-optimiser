# Wave: entry 2706 (2026-12-26)

## 2706. sycl on arc b580 effective memory bandwidth 300 gb/s versus memtest-vulkan 420 — iq quants utilize under 200 — engines do not reach theoretical bandwidth — operator measurement — https://github.com/ggml-org/llama.cpp/discussions/23313

- Grade: C+ (operator measurement)
- Bucket: intel-arc. The realization gap quantified on Intel: the best-performing engine achieves 71 percent of the memory benchmark's bandwidth, and low-bit IQ quants drop under half — decode speed predictions from theoretical bandwidth overstate what any real engine delivers, and the shortfall is kernel-quality-dependent, not hardware-fixed. Reinforces the decode-arithmetic caveat: bandwidth divided by bytes-per-token is an upper bound engines rarely approach.
