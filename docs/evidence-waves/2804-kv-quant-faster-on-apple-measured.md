# Wave: entry 2804 (2026-12-26)

## 2804. kv cache quantization made it faster not just smaller on apple silicon: q8_0 at 64k context gives 17.3 tok/s versus f16 11.4 while nearly halving memory — flash attention alone slightly negative — controlled measurement — https://automatone.win/blog/kv-cache-quantization-measured-ollama

- Grade: B+ (controlled measurement)
- Bucket: kv-cache. Direct tension with the cuda-side finding that kv quantization is surprisingly harmful: on metal the decompression math is cheap enough that bandwidth savings win outright — decode speed AND memory both improve at long context. The quantization-speed trade is hardware-implementation-dependent, not universal — conflicting evidence across platforms means engine defaults must be per-platform. Also isolated: flash attention alone was slightly negative on this hardware.
