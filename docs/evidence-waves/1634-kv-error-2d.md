# Wave: entry 1634 (2026-12-24)

## 1634. kv cache quantization error accumulates two-dimensionally: across layers and across sequence positions, causing token flipping and factual errors even when single-token error is negligible — kvtuner analysis — https://arxiv.org/html/2502.04420v5
- Grade: A- (systematic analysis)
- Bucket: serving-memory. KV quantization is not locally bounded: errors compound along both model depth and sequence length. Single-layer measurements of quantization quality are meaningless — the failure mode is accumulation-driven, worst in exactly the long-context regime where KV quantization is most needed. Explains the ledger's earlier long-context quantization cliff findings mechanistically.
