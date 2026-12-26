# Wave: entry 3080 (2026-12-26)

## 3080. constrained decoding mask generation spans 36 to 7069 microseconds per token across engines for identical json schema: structured output cost is a 200x implementation variable — measurement — https://proceedings.mlsys.org/paper_files/paper/2025/file/5c20ca4b0b20b0bd2f1d839dc605e70f-Paper-Conference.pdf

- Grade: A (peer-reviewed measurement)
- Bucket: serving. The structured-output cost extremum quantified: at 7ms per token the mask computation exceeds the model forward pass entirely — constrained decoding in naive engines doubles or worse per-token latency while optimized engines make it negligible. Engine and library selection determines whether structured output is free or dominant. Validates engine-selection being one of the largest controllable serving variables.
