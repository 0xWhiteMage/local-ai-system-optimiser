# Wave: entry 4780 (2026-12-26)

## 4780. measured cpu-only llama prefill to decode-step ratios reach 86-103x at 2048 context versus 6-8x at 128 context confirming prefill cost scales quadratically while decode stays flat — measurement — https://doi.org/10.51483/ijaiml.2970

- Grade: B (controlled measurement)
- Bucket: serving. The prefill scaling replication: prefill-decode cost ratio grows from 6x to 100x across context lengths making long-context serving prefill-dominated by an order of magnitude — ratio grows 15x. quadratic confirmed. replicated.
