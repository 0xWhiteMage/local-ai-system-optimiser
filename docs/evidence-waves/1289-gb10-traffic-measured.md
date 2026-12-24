# Wave: entry 1289 (2026-12-24)

## 1289. gb10 decode memory traffic measured live: mistral 7b reads 13.47 gib per token at 83 percent of specified bandwidth — l2 counter method — https://arxiv.org/abs/2611.29915
- Grade: A- (method validated within 0.005-0.28% on known transfers, non-attached sampling)
- Bucket: gb10-bandwidth. Direct measurement of GB10 inference memory traffic: Mistral 7B decode moves 13.47 GiB per token — weights plus KV — at 83% of NVIDIA's specified bandwidth. Every GPU access crosses C2C since the GPU has no local memory. Decode bandwidth utilization in production engines is high: little headroom exists for software-level improvement — quantization (fewer bytes) is the only real lever.
