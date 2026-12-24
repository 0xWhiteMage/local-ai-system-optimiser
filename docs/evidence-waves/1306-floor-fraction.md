# Wave: entry 1306 (2026-12-24)

## 1306. achieved memory-floor fraction falls as bandwidth rises: l4 reaches 81 percent but h100 only 27 — faster memory yields diminishing latency gains — 44-cell study — https://arxiv.org/html/2605.30571
- Grade: A (controlled 44-cell cross-GPU sweep with bootstrap-validated interventions)
- Bucket: bandwidth-reality. Batch-1 decode's dirty secret: faster memory does not scale latency proportionally — L4 achieves 81% of its analytic memory floor while H100 manages only 27%, because launch overhead and runtime effects grow relative to transfer time. And quantized paths don't deliver their theoretical traffic reduction: nf4/marlin recover only part of the 4x weight savings. Memory savings matter only when the runtime realises them.
