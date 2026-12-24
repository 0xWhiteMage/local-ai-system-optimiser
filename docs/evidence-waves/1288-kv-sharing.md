# Wave: entry 1288 (2026-12-24)

## 1288. memory sharing opportunities beyond allocation: parallel sampling and beam search multiply kv sharing potential — pagedattention analysis — https://dl.acm.org/doi/pdf/10.1145/3600006.3613165
- Grade: A (peer-reviewed)
- Bucket: memory-efficiency. KV memory sharing compounds the allocation win: parallel sampling and beam search share prefix KV across sequences — impossible in contiguous pre-allocation systems. Memory efficiency is multiplicative across allocation design, sharing exploitation, and eviction policy: each layer independently gates achievable capacity.
