# Wave: entry 3653 (2026-12-26)

## 3653. 4-bit quantization accelerates only the 72b model while smaller models match non-quantized speed because memory bandwidth determines whether reduced bytes translate to reduced time — measurement — https://aclanthology.org/2024.findings-acl.726.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: quantization. The size-dependence of quantization benefit documented: byte reduction helps only when bandwidth-bound so the same quantization yields speedup or nothing depending on whether the workload saturates memory — model size and hardware bandwidth jointly determine the outcome. Quantization is a capacity tool first a speed tool second.
