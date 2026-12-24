# Wave: entry 1154 (2026-12-24)

## 1154. ollama silent cpu fallback on amd: 15.89 vs 132.48 tok/s with no error in any log — five failure modes inventoried — marco orta — https://ortamarco.me/en/blog/ollama-amd-gpu-silent-cpu-fallback/
- Grade: B+ (three weeks of controlled measurement across Windows/Linux/WSL2, failure inventory with fixes)
- Bucket: silent-fallbacks. AMD GPU serving fails silently in five documented ways: after a driver reinstall Ollama serves on CPU at 15.89 tok/s versus 132.48 — an 8.3x penalty appearing in no log. Corroborates the suspend/resume fallback advisory and generalises it: silent CPU fallback is a cross-platform, cross-cause failure mode that only throughput monitoring catches.
