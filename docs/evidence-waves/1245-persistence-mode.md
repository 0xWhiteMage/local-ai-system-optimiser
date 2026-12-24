# Wave: entry 1245 (2026-12-24)

## 1245. gpu persistence mode: snapshot restores cost 21.63s without versus 6.84s with — each idle-gpu query re-initializes for about 2 seconds — nodus measurement — https://research.nodus-compute.ai/papers/several-models-per-gpu.pdf
- Grade: B+ (controlled same-test comparison across fresh hosts)
- Bucket: gpu-persistence. Persistence mode cost quantified in production infrastructure: without it, every GPU query on an idle GPU pays ~2s re-initialization — turning 6.84s model-snapshot restores into 21.63s. Vendor documentation confirms 1-3s ECC scrubbing per initialization. On headless inference servers where nothing holds the GPU open, persistence mode is the difference between interactive and broken latency.
