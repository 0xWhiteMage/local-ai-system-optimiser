# Wave: entry 2059 (2026-12-25)

## 2059. kv cache memory scales linearly with sequence length per model: llama-3-70b needs 2.7gb per 8192-token sequence — capacity arithmetic documented — https://arxiv.org/html/2410.17840
- Grade: B+ (documented arithmetic)
- Bucket: kv-cache. The capacity constraint quantified per model: concurrent-request capacity is memory divided by per-sequence kv — a few tens of requests maximum even on datacenter parts. On 128gb unified-memory hosts the same arithmetic applies: long-context multi-user serving exhausts memory fast. The step-function cliff evidence applies with exact numbers.
