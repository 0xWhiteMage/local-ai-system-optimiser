# Wave: entry 4597 (2026-12-26)

## 4597. fp8 quantization is effectively lossless across all model scales while well-tuned int8 achieves only 1-3 percent accuracy degradation across over 500000 evaluations making fp8 the only universally safe format — measurement — https://aclanthology.org/2025.acl-long.1304.pdf

- Grade: A- (peer-reviewed measurement, ACL, 500k evaluations)
- Bucket: serving. The quantization safety hierarchy validated at scale: fp8 is free int8 nearly free int4 model-dependent making datatype selection a per-model decision — fp8 lossless. int8 1-3 percent. int4 variable.
