# Wave: entry 1322 (2026-12-24)

## 1322. speculative decoding inflection point: long sequences flip verification economics — speedup grows with batch beyond critical length — magicdec analysis — https://arxiv.org/html/2408.11049v4
- Grade: A- (peer-reviewed mechanism analysis with measurements)
- Bucket: speculative-decoding. Speculative decoding's batch-size penalty inverts at long context: short sequences go compute-bound as batch grows (verification cost rises), but long sequences stay memory-bound because KV-cache loading dominates — verification and decoding share the same KV read, so verification is nearly free. There is a critical sequence length beyond which speculation HELPS at large batch — regime-dependent, never universal.
