# Wave: entry 3193 (2026-12-26)

## 3193. coreml with compute units set to all routes computation to the gpu rather than the neural engine on macos: measured ane power zero — the vendor api does not do what it documents — measurement — https://atomgradient.github.io/hybrid-ane-mlx-bench/paper.pdf

- Grade: B+ (controlled measurement)
- Bucket: apple-silicon. The vendor-api divergence documented on target hardware: official frameworks silently substitute execution units — acceleration claims require power-measurement verification, not api configuration. Genuine batched ane dispatch achieves 11.3x speedups proving the hardware capability exists but the sanctioned path does not use it. Measurement over documentation, again.
