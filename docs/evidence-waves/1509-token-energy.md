# Wave: entry 1509 (2026-12-24)

## 1509. energy per token falls 10x across output lengths at fixed batch: 7.46 to 0.72 joules per token as output grows 10 to 512 tokens — decomposed energy measurement — https://www.computer.org/csdl/proceedings-article/iiswc/2026/428300a188/2l8LAnaPG2Q
- Grade: A (peer-reviewed systematic measurement)
- Bucket: serving-energy. The token-energy decomposition measured: fixed prefill plus per-token marginal cost means short outputs carry the fixed cost — 7.46 J/token at 10 output tokens versus 0.72 at 512. Token-normalized energy is meaningless without output-length context. Batching gains are context-bounded: batch-16 helps 6.31x at 512 context but only 1.17x at 4K — long contexts eat the batching advantage.
