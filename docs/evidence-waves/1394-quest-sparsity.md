# Wave: entry 1394 (2026-12-24)

## 1394. query-aware sparsity: most kv entries are irrelevant to any given query — 5-10x cache sparsity lossless on longbench tasks, decode 2.23x at 32k — quest — https://proceedings.mlr.press/v235/tang24l.html
- Grade: A (peer-reviewed)
- Bucket: sparse-attention. Decode-side sparsity validated: query-aware selection keeps only 1/5 to 1/10 of KV entries with lossless accuracy across six LongBench tasks — because most cached tokens are irrelevant to any given query. Decode attention cost scales with cache length only because we read everything; relevance-gated reading breaks the scaling.
