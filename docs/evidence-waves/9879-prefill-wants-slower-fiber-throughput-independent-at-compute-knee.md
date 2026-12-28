# Wave: entry 9879 (2026-12-26)

## 9879. Optical Broadcast Memory analysis for LLM serving: prefill and decode have opposite bandwidth preferences — decode wants maximum fiber rate, but at the compute knee prefill throughput does NOT depend on the fiber rate, so lighting k times fewer wavelengths per prefill accelerator raises tokens-per-pass k-fold for free, because a pass can apply a streamed weight to only as many tokens as the accelerator keeps up with at the fiber rate (262 at 3.2 TB/s). Optimal hardware configuration is asymmetric across inference phases: the fastest interconnect is optimal for one phase and wasteful for the other, and the naive uniform-max-bandwidth design forfeits throughput the physics gives away free. Bandwidth above the compute knee is not neutral, it is harmful — it shortens passes without accelerating them. Phase-aware asymmetric provisioning contradicts the standard more-bandwidth-is-better heuristic with measured evidence. https://arxiv.org/abs/2612.24686

- Grade: A-
- Bucket: memory-hierarchy
