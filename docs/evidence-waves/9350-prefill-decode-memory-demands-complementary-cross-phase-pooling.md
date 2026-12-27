# Wave: entry 9350 (2026-12-26)

## 9350. Disaggregated serving wastes complementary memory: prefill GPUs use little HBM for active prompts and can offload prefix caches to host DRAM, leaving substantial HBM idle, while decode HBM saturates with KV — sparse attention reduces per-step reads but the complete KV history must stay resident, saturating capacity before compute; cross-phase KV pooling over NVLink exploits the complementarity. https://arxiv.org/abs/2612.15197

- Grade: A-
- Bucket: memory-hierarchy
