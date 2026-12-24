# Wave: entry 1605 (2026-12-24)

## 1605. apple silicon inference myths measured away: lower-bit quantization is not a defacto promise of faster inference, dequantization overhead can dominate — profiling study — https://arxiv.org/html/2508.08531
- Grade: A (peer-reviewed, ACM measurement journal)
- Bucket: apple-silicon. Peer-reviewed profiling debunks the universal quantization-speedup claim on Apple Silicon: dequantization overhead, compute throughput, and cache residency interact so that lower bitwidths can be slower. The large unified memory makes Apple cost-effective specifically for ULTRA-large models — the advantage is capacity-shaped, not speed-shaped. Confirms the ledger's replication of lower-bit-not-faster findings across independent teams.
