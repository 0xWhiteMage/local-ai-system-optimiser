# Wave: entry 9253 (2026-12-26)

## 9253. The 1/W law: tokens per watt halves every time the context window doubles — a larger window shrinks the KV-cache concurrency limit while GPU power draw stays roughly unchanged; at 64K context an H100 holds 16 sequences in flight (1.5 tok/W) vs 256 sequences at 4K (17.6 tok/W) — a 40x energy-efficiency variation across identical hardware purely from serving context. https://arxiv.org/abs/2603.17280

- Grade: A
- Bucket: power-governance
