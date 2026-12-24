# Wave: entry 1155 (2026-12-24)

## 1155. wsl2 gpu inference: /dev/kfd absent but hip computes through dxg — yet ollama cannot use the gpu at all — orta measurement — https://ortamarco.me/en/blog/ollama-amd-gpu-silent-cpu-fallback/
- Grade: B+ (systematic capability probing)
- Bucket: platform-stack. Inside WSL2: /dev/kfd doesn't exist but /dev/dxg does, HIP compute works — yet Ollama cannot use the AMD GPU at all. The WSL2 GPU-compute illusion: compute capability exists without serving-framework usability. Combined with native Linux beating Windows 6.7-19.5%, the platform hierarchy for AMD inference is native-Linux >> Windows >> WSL2.
