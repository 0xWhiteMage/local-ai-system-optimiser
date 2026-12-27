# Wave: entry 9218 (2026-12-26)

## 9218. Hybrid CPU-GPU MoE engines change greedy decoding outputs with expert placement because the two devices use different arithmetic for experts — placement-invariant inference requires a GPU expert kernel that bitwise replays the CPU arithmetic; placement is a correctness variable, and CPU decompresses entropy-coded lossless formats too slowly to keep up with memory reads — lossless compression is CPU-decode-bound. https://arxiv.org/abs/2611.27604

- Grade: A-
- Bucket: correctness
