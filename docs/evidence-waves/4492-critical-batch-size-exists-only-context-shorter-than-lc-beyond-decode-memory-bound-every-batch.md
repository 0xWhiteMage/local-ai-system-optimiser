# Wave: entry 4492 (2026-12-26)

## 4492. critical batch size exists only when context length is shorter than a hardware-dependent threshold beyond which decode is memory-bound at every batch size making batching useless — analysis — https://arxiv.org/abs/2612.19087

- Grade: A- (analytical derivation)
- Bucket: serving. The batching limit theoretical: beyond a critical context length no batch size can escape memory bandwidth making long-context serving fundamentally capacity-limited — batching has limits. Context determines. Memory wall absolute.
