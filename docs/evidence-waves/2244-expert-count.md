# Wave: entry 2244 (2026-12-25)

## 2244. moe expert count matters more than parameter count for speed on bandwidth-bound hardware: 128 experts beat 256 by 33 percent — measured — https://github.com/tahircengiz/strix-halo-llm-benchmarks
- Grade: B+ (measured comparison)
- Bucket: inference-architecture. The moe bandwidth arithmetic confirmed: fewer active experts means fewer bytes read per token. Model selection for memory-bandwidth-bound inference should weigh expert count directly — a smaller-param model with more experts can be slower than a larger-param model with fewer. Reframes the model-choice decision on unified-memory hardware.
