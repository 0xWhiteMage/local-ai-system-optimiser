# Wave: entry 9255 (2026-12-26)

## 9255. NVFP4 quantization metadata is itself a memory cost: every sixteen 4-bit weights share an 8-bit scale occupying several GB per GPU — 7.03 GiB of routed-expert scales compress losslessly to 3.87 GiB; changing storage order and staging halved a 24-row expert-layer call (680→328us) — quantization metadata layout is first-order. https://arxiv.org/abs/2612.19178

- Grade: A-
- Bucket: quantization
