# Wave: entry 4076 (2026-12-26)

## 4076. on strix halo bf16 fp16 and int8 wmma all run at the same rate meaning int8 quantization saves memory bytes but zero compute: quantization benefit is memory-only on this hardware — measurement — https://arxiv.org/abs/2612.13120

- Grade: A- (controlled hardware measurement)
- Bucket: amd. The quantization compute ceiling measured on gfx1151: integer and float matrix rates are identical making quantization purely a bandwidth and capacity play with no compute upside — quantization value is hardware-dependent. Int8 is free bytes not free compute. Hardware determines what quantization buys.
