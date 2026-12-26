# Wave: entry 2933 (2026-12-26)

## 2933. kv eviction fails to adapt to dynamic attention patterns during decoding — the saliency shift problem — and marginal tokens are collectively significant though individually unimportant — neurips measurement — https://proceedings.neurips.cc/paper_files/paper/2025/file/45790132b9f91b5787232e1cbe0712fc-Paper-Conference.pdf

- Grade: A (peer-reviewed)
- Bucket: serving. Two structural failures of token eviction isolated: importance shifts during decoding so irreversible eviction discards what becomes important later, and marginal tokens aggregate into significance that per-token scoring misses. Long-context cache compression is lossy in ways per-token metrics cannot capture — replication of the answer-evidence gap at the mechanism level. Capacity planning with full cache beats clever eviction when memory allows.
