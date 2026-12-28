# Wave: entry 9761 (2026-12-26)

## 9761. Architecture measurement across DeepSeek-V3.2 and Llama 4 with token-, page-, and window-level sparse attention: LLM inference now mixes bulk sequential weight transfers with variable sparse KV accesses, and fixed-granularity memory interfaces break on the hybrid — fine-grained interfaces pay command/address overhead on bulk transfers while coarse row-level systems overfetch and waste energy as spatial locality deteriorates; variable-granularity access scaling 128B-4KB to match workload locality improves end-to-end decode 8.7-14.1% over an HBM4 baseline. Sparse attention does not just move the memory wall — it changes the granularity structure of the traffic: memory-system benefit depends on matching transfer granularity to access granularity, which is now heterogeneous within a single model forward pass. https://arxiv.org/abs/2612.36913

- Grade: B+
- Bucket: memory-hierarchy
