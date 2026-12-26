# Wave: entry 3503 (2026-12-26)

## 3503. w4a16 is the most cost-efficient quantization for synchronous serving while w8a8 dominates asynchronous continuous batching: the optimal format depends on the serving mode not just the model — measurement — https://aclanthology.org/2025.acl-long.1304.pdf

- Grade: A- (peer-reviewed measurement, 500k evaluations)
- Bucket: quantization. The serving-mode quantization interaction documented across half a million evaluations: decode-heavy batched serving favors activation-quality-preserving formats while single-stream favors weight compression — the best quantization is a deployment property. Model-level quantization advice without serving context is incomplete.
