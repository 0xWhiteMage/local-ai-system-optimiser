# Wave: entry 9557 (2026-12-26)

## 9557. Local MoE serving measurement: during prefill and concurrent decoding a single forward pass can activate more experts than memory holds, so demand-loading whole experts from SSD stalls inference regardless of streaming bandwidth; keeping an executable low-precision base resident for every expert and fetching only the missing refinement data converts the stall into a smaller incremental read, and routing-history precision selection outperforms uniform precision lowering which degrades quality model-wide. Offloading design must handle activation bursts wider than memory capacity, not just average sparsity. https://arxiv.org/abs/2612.16084

- Grade: B+
- Bucket: memory-hierarchy
