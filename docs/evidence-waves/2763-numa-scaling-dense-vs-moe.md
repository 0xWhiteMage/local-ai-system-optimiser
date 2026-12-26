# Wave: entry 2763 (2026-12-26)

## 2763. dual-socket scaling architecture-dependent: dense llama 70b scales 182-190 percent on dual epyc but deepseek-v3 moe only 15 percent despite double bandwidth — bandwidth efficiency falls 64 to 35 percent — upstream measurements — https://github.com/ggml-org/llama.cpp/discussions/19037

- Grade: B+ (controlled cross-platform measurements)
- Bucket: numa. The numa scaling answer is model-architecture-dependent: dense models scale near-linearly across sockets with correct placement because decode reads stream predictably, while moe expert routing scatters access across all memory regardless of placement — the interconnect tax is structural for moe. Bandwidth efficiency halves exactly when bandwidth doubles. Multi-socket decode value depends on what the model does, not what the machine has.
