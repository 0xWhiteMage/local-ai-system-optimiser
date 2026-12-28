# Wave: entry 9861 (2026-12-26)

## 9861. Long-context serving VRAM accounting: even with grouped-query attention, 128k-token Llama-3.1-8B uses 16-25 GB of KV state PER SEQUENCE — exceeding 32 GB GPUs outright and saturating 96 GB H100s at batch size 4, while training-free multipole virtualisation measurements show 95-99% of distant KV leaves can evaluate in low-precision tiers without host RAM access and only 1.3-5.0% of critical leaves need exact treatment. The KV arithmetic is brutal and simple: usable batch size at long context is single digits even on flagship datacenter GPUs, so per-request cost at long context is dominated by memory residency rather than compute. Consumer and workstation GPUs are not slightly worse at long context — they are in a different regime entirely, where virtualisation across host memory is the only viable path and the accuracy-critical subset is small enough to make it work. Batch-capacity claims in serving literature implicitly assume contexts short enough for the arithmetic to fit. https://arxiv.org/abs/2612.21735

- Grade: A-
- Bucket: memory-hierarchy
