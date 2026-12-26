# Wave: entry 3464 (2026-12-26)

## 3464. single-request decode time decomposes into linear bilinear and quadratic terms in output length because each step re-reads the accumulated kv cache: long responses cost quadratically not linearly — measurement — https://arxiv.org/html/2611.37527

- Grade: A- (peer-reviewed measurement)
- Bucket: decode-physics. The long-output cost structure formalized: kv accumulation makes per-token cost rise through the generation itself — the last token is more expensive than the first. Extra devices give sub-linear speedup because per-step overhead does not scale. Ultra-long responses are a distinct cost regime serving must price separately.
