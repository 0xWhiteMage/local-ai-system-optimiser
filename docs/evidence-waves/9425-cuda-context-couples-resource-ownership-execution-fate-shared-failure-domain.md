# Wave: entry 9425 (2026-12-26)

## 9425. Multi-tenant GPU hazard: CUDA contexts couple resource ownership with execution fate, so dynamic multiplexing (MPS-style) places all tenants in one shared failure domain — a single tenant CUDA fault can disrupt peers, while spatial partitioning locks SM splits permanently; fault isolation and elastic sharing are structurally opposed in the stock primitives. https://arxiv.org/abs/2612.19616

- Grade: A-
- Bucket: correctness
