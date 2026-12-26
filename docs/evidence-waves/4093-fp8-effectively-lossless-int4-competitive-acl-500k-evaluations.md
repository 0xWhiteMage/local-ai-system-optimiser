# Wave: entry 4093 (2026-12-26)

## 4093. fp8 quantization is effectively lossless across all model scales while int4 weight-only is more competitive than expected across 500000 evaluations: quantization accuracy is format-dependent not bit-count-dependent — measurement — https://aclanthology.org/2025.acl-long.1304.pdf

- Grade: A+ (acl comprehensive study)
- Bucket: serving. The quantization accuracy map documented at scale: fp8 being lossless while int4 remains competitive breaks the assumption that accuracy scales with bit width making quantization choice a format selection not a precision sacrifice — quantization quality is scheme-dependent. Bits dont determine accuracy. Format design determines accuracy.
