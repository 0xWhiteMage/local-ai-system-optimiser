# Wave: entry 2451 (2026-12-25)

## 2451. io uring benefits depend on configuration and queue depth: polling modes improve up to 1.7x but trade cpu — no single configuration dominates — systematic study — https://doi.org/10.1145/3534056.3534945
- Grade: A- (systematic peer-reviewed study)
- Bucket: io-storage. The io-api-selection landscape: io uring is not automatically faster — configuration determines outcome, and polling trades cpu for latency. Even storage apis join the universal pattern: performance is configuration-dependent with tradeoffs, not a strict improvement. Model loading and offload paths inherit this — the fastest api depends on the cost you can pay.
