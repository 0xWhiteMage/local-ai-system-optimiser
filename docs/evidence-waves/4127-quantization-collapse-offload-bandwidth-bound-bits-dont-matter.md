# Wave: entry 4127 (2026-12-26)

## 4127. under full cpu offload 2-bit 4-bit and 8-bit quantization collapse into a narrow decode band despite 3.1x size span because the bottleneck is bandwidth not compute: precision stops mattering when memory-bound — measurement — https://doi.org/10.1109/icitce70363.2026.11741414

- Grade: A- (controlled measurement)
- Bucket: serving. The quantization irrelevance zone documented: when fully bandwidth-bound all precisions perform identically because the bottleneck is byte movement not byte size making quantization choice irrelevant for offloaded decode — precision only matters when compute matters. Quantization is invisible under bandwidth saturation. Bits dont matter when bandwidth binds.
