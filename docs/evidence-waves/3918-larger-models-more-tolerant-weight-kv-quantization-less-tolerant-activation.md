# Wave: entry 3918 (2026-12-26)

## 3918. quantization tolerance scales with model size in opposite directions: larger models tolerate weight and kv quantization better but activation quantization worse — measurement — https://proceedings.mlr.press/v235/li24bb.html

- Grade: A (icml measurement)
- Bucket: kv-cache. The quantization-size interaction quantified: weight outlier distributions narrow with scale while activation outliers grow — the safe bitwidth for weights rises with model size but falls for activations. Quantization advice is size-and-tensor-type-specific. No universal quantization policy exists even within one model family.
