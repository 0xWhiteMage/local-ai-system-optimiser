# Wave: entry 2906 (2026-12-26)

## 2906. speculative decoding anatomy on consumer hardware: sampling overhead negligible 2.2 percent vindicating cpu-float32 design, but a draft slower than its target cannot produce speedup at any k or acceptance rate — framework overhead dominates model size at small scale — measurement — https://arxiv.org/abs/2607.17283

- Grade: B+ (controlled measurement)
- Bucket: serving. The speculative viability arithmetic isolated: correctness-critical sampling math costs almost nothing even on cpu — but framework per-step overhead (python dispatch, kernel launch) dominates small models, making drafts slower than targets. Speculative decoding viability is a framework-overhead question before it is an acceptance-rate question. At small scale the implementation tax exceeds the model cost entirely.
