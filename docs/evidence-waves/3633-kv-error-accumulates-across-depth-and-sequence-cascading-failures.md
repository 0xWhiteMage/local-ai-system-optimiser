# Wave: entry 3633 (2026-12-26)

## 3633. kv quantization error accumulates across model depth and sequence length causing token flipping and cascading generation errors particularly harmful in mathematical reasoning where single-value corruption invalidates entire chains — measurement — https://aclanthology.org/2026.acl-long.326.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: quantization. The error-accumulation consequences mechanized: small per-token errors compound across thousands of tokens making short-context validation misleading for long-context deployment — the accumulation is workload-length-dependent. Reasoning chains amplify because logical consistency depends on every step. Validates the accumulation-length interaction findings.
