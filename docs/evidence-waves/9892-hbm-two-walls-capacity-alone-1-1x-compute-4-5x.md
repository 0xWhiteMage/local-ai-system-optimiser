# Wave: entry 9892 (2026-12-26)

## 9892. RIHA RRAM-in-HBM architecture analysis on B200 with eight HBM3E stacks: decoding hits a capacity wall then a bandwidth wall in sequence, and between the two walls throughput rises little — so added capacity must also compute. Measured against the GPU baseline, capacity-PLUS-in-memory-compute raises decoding throughput of GPT-3-175B, Llama-3-70B, and Qwen3-235B to 4.1-5.3x at 21-42% of the energy per token, while added capacity ALONE gives only 1.1-1.3x. Memory scaling without compute scaling hits the second wall immediately: the bandwidth wall binds exactly where the capacity wall is removed, so memory-tier expansion investments yield a tenth of their expected value when the tiers are not co-designed. Energy per token and throughput improve together when data movement is eliminated — the memory wall is a movement-cost wall, and capacity expansion without movement reduction is nearly worthless for decode. https://arxiv.org/abs/2612.07388

- Grade: A-
- Bucket: memory-hierarchy
