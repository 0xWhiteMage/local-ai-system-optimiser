# Wave: entry 9536 (2026-12-26)

## 9536. Video world model KV quantization analysis: key quantization produces smaller reconstruction errors than value quantization yet surprisingly larger output degradation — key perturbations change attention logits and shift which temporal-spatial tokens the queries select, so damage flows through the selection path rather than the reconstruction path; reconstruction error is the wrong proxy for quantization damage wherever attention selection mediates output, and 2-bit methods nearly lossless on static benchmarks still cause severe temporal flickering in generative video. https://arxiv.org/abs/2609.26425

- Grade: A-
- Bucket: quantization-compression
