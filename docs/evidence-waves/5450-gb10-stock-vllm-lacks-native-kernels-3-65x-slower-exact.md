# Wave: entry 5450 (2026-12-26)

## 5450. stock gb10 vllm builds lack native sm121 blackwell kernels due to a cmake architecture guard bug making them 3.65x slower than native compiled builds with identical hardware and model — reproducible measurement — https://forums.developer.nvidia.com/t/dgx-spark-13-49-tok-s-with-qwen3-5-35b-native-sm121-kernel-build-guide/365083

- Grade: B+ (reproducible measurement)
- Bucket: gb10. HIGH VALUE the kernel compilation dominance: stock software leaves 3.65x performance unused because architecture kernels are missing making build configuration the first order gb10 speed variable — measured replicated. engine build owned not os.
