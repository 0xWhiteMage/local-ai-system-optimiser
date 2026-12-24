# Wave: entry 1720 (2026-12-24)

## 1720. dgx spark gpu bandwidth measured 200-247 gb/s across four makers' units — 73-90 percent of spec depending on test; single cpu core sees only 38 gb/s — cross-vendor measurement — https://gpuwerk.com/dgx-spark/guides/dgx-spark-memory-bandwidth-measured/
- Grade: B+ (multi-unit cross-maker measurement)
- Bucket: gb10-architecture. Real bandwidth is test-shape-dependent even on identical hardware: clpeak reads 234-247 while STREAM triad manages 200-213. Single-core bandwidth at 38 GB/s means a cpu-only fallback is 5-6x below what the gpu can pull — the suspend/resume silent-fallback penalty quantified. Decode efficiency at 73-87% of spec matches the Apple M5 Max and beats the RTX 5090 on identical tests — unified memory is competitive when measured honestly.
