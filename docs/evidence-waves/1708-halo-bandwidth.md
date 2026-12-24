# Wave: entry 1708 (2026-12-24)

## 1708. strix halo memory bandwidth measured far below spec: gpu copy 76-82 percent of 256 gb/s sheet, cpu stream only 39.6 percent; tuned performance profile plus radv is the best measured path at 234/221 gb/s — pondhouse and shisa-ai measurements — https://www.pondhouse-data.com/blog/strix-halo-llama-cpp-local-ai-tuning
- Grade: B+ (independent cross-lab measurements)
- Bucket: hardware-limits. Strix Halo's memory reality: measured bandwidth 76-82% of spec for the GPU and under 40% for CPU access — the asymmetry means cpu-offload strategies pay double. Software stack choice moves measured bandwidth 10% (tuned+RADV 234 vs amdvlk default 214) — driver path is a first-order variable on unified-memory AMD too, corroborating the GB10 driver findings cross-vendor.
