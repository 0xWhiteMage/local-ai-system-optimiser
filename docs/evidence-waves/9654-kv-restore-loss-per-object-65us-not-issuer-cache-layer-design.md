# Wave: entry 9654 (2026-12-26)

## 9654. Measurement of vLLM-LMCache KV-cache restore on NVMe: the time lost against raw device reads is host work done once per stored object, about 65 microseconds — constant across I/O thread counts and drive counts, and reappearing in LMCache server mode and SGLang HiCache; the staging-memory requirement has a different cause, because staging is released only when the whole restore finishes. Moving I/O issuing onto the GPU attacks the wrong bottleneck — the loss is a per-object cache-layer design cost, not an issuer cost. Blame attribution in serving-stack optimization must measure decomposition before redesign. https://arxiv.org/abs/2610.21241

- Grade: A-
- Bucket: memory-hierarchy
