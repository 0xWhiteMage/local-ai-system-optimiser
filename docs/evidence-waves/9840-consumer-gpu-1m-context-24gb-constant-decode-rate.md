# Wave: entry 9840 (2026-12-26)

## 9840. KVQSA zero-backbone-training measurement on consumer-scale hardware: a 30B-class model in IQ4_XS with fused FP16/Q8_0/Q4_0 block-sparse CUDA kernels sustains 49.85 to 47.71 tok/s from 8K to 1M tokens — decode rate nearly constant across 125x context growth — in 24.43 GB VRAM, with 5.18x GPU-KV decode and 1.63x prefill speedups at 1M tokens and up to 48.89x under PCIe host-KV offload, using routing heads under 0.2% of parameters distilled in 20.2 seconds from 6 unlabeled documents. Million-token consumer inference is achievable without backbone retraining: the bandwidth wall is a design choice, not a hardware constant. But note the composition — quantization, sparse routing, host offload, and CUDA-graph reuse each contribute, so the result is evidence about a deployable configuration, not about any single technique. Long-context viability on workstation GPUs depends on the full memory-hierarchy strategy, not on sparse attention alone. https://arxiv.org/abs/2612.38596

- Grade: A-
- Bucket: memory-hierarchy
