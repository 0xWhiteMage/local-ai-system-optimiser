# Wave: entry 5645 (2026-12-26)

## 5645. quantizing fp16 to q2 cuts memory 5.6x but yields only 2x decode speedup across gpu apple silicon and cpu substrates making quantization speedup systematically sublinear with memory reduction because dequantization overhead and non weight memory consume the savings — controlled measurement — https://zenodo.org/records/22898007/files/Research_Paper_Local_LLM.pdf

- Grade: B+ (controlled measurement)
- Bucket: quantization-evidence. The quantization sublinearity: decode speedup is consistently half the memory reduction ratio making quantization arithmetic overpredict benefits — measured.
