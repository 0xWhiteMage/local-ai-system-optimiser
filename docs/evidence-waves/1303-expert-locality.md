# Wave: entry 1303 (2026-12-24)

## 1303. consecutive tokens often select the same experts: temporal locality in expert routing enables speculative expert reuse — moe speculative decoding — https://arxiv.org/abs/2610.34440
- Grade: B+ (measured routing-behavior analysis across multiple MoE families)
- Bucket: moe-serving. Expert routing exhibits temporal locality: consecutive tokens frequently activate identical experts, so per-token expert weight reads can be amortized or predicted. Memory-traffic models assuming independent routing per token overstate MoE decode cost — real routing correlation is an exploitable systems property.
