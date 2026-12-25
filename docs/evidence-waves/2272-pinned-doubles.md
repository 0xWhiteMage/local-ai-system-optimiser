# Wave: entry 2272 (2026-12-25)

## 2272. pinned expert memory doubles moe prefill: 166 to 392 tok/s — pageable memory forces staging-buffer copies at half pcie speed — measured — https://inovello.dev/writeups/qwen3-flash-next-2x3090-expert-cache/
- Grade: A- (controlled measurement)
- Bucket: gpu-inference. The offload-transfer mechanism quantified end-to-end: pageable memory costs a bounce-copy through staging, pinned memory is one dma. The pinned-allocation tradeoff appears again — performance versus the freeze-class risk documented in the doctor integration. The performance case for pinning is large; the safety case for caution equally documented. Engine-level decision correctly.
